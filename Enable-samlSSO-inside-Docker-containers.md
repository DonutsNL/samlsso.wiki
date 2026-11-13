# Running samlSSO in Docker, Containers & Behind Reverse Proxies

*With special thanks to [@andreaPress](https://github.com/andreaPress) and [@eduardomozart](https://github.com/eduardomozart) for researching, testing, and contributing the foundational Docker and reverse-proxy configurations documented on this page.*

Running GLPI inside Docker, Podman, or Kubernetes works reliably with `samlSSO`, **provided you account for six container-specific caveats** that default PHP/GLPI container images do not configure out of the box.

---

## Summary of Container Caveats (Checklist)

Before diving into `docker-compose.yaml` templates, make sure every item below is accounted for in your deployment:

| # | Caveat | Symptom If Missed | Required Fix |
| :--- | :--- | :--- | :--- |
| **1** | **Official `glpi/glpi` image ignores `PHP_INI_*` env vars** | Memory limit stays `128M` and cookies stay unconfigured despite `environment:` vars | Mount a `.ini` file at `/usr/local/etc/php/conf.d/glpi.ini` *(note: the old `glpi-project/glpi` image is deprecated; use `glpi/glpi`)* |
| **2** | **Misaligned HTTPS cookie flags (`cookie_secure` / proxy scheme)** | `"Session Expired"`, `"Invalid CSRF token"`, or redirect to `/index.php?error=3` after IdP login | Set `session.cookie_secure = On`, `session.cookie_httponly = On`, `session.cookie_samesite = "Strict"` (or `"Lax"`) in `glpi.ini` and align `TrustedProxies` |
| **3** | **PHP `memory_limit` defaults to `128M`** | Container worker silently crashes / restarts (`502 Bad Gateway`) on large SAML assertions | Set `memory_limit = 512M` in `glpi.ini` |
| **4** | **TLS offloading (`HTTPS -> proxy -> HTTP -> container`)** | Symfony blocks access (*"allow session cookies only in a secure context"*) OR SAML fails with *"Destination validation failed (`http://` vs `https://`)"* | 1) Forward `X-Forwarded-Proto`/`Host`/`Port` from proxy<br>2) Add `Request::setTrustedProxies(...)` in `config/config_db.php`<br>3) Enable **Requests Proxied** (`proxied`) on `samlSSO`'s **Transit** tab |
| **5** | **Ephemeral container filesystems & `glpicrypt.key`** | Encrypted DB private keys become unreadable after recreating containers | Persist `/var/glpi` (especially `config/glpicrypt.key`), OR mount your SP private key via Docker/K8s secrets using **SP Private Key Source = `file` or `env`** |
| **6** | **Multi-replica / load-balanced containers** | Intermittent `"GLPI did not expect an assertion"` when Pod B handles the ACS POST initiated on Pod A | Enable sticky sessions at the ingress/load balancer OR configure shared PHP session storage (e.g., Redis) + align `TZ` / NTP across pods |

---

## Step 1: Required Custom PHP Configuration (`glpi.ini`)

The official [`glpi/glpi` Docker Hub image](https://hub.docker.com/r/glpi/glpi#custom-php-configuration) no longer supports legacy `PHP_INI_*` environment variables (which belonged to the retired `glpi-project/glpi` image). Instead, mount a custom `.ini` file into `/usr/local/etc/php/conf.d/glpi.ini`:

```ini
; ./glpi/php/conf.d/glpi.ini

; 1. Prevent OOM crashes when verifying large SAML XML responses (Entra ID / ADFS groups)
memory_limit = 512M

; 2. Hardened session cookie attributes (both "Strict" and "Lax" are supported; avoid "None")
session.cookie_httponly = On
session.cookie_samesite = "Strict"
session.cookie_secure = On

; 3. Align PHP runtime clock with your timezone (SAML NotBefore / NotOnOrAfter & LoginState cutoffs)
date.timezone = "UTC"
```

> [!TIP]
> **Why `session.cookie_samesite = "Strict"` Works Natively with `samlSSO`:** Unlike traditional SAML plugins that break when browsers withhold cookies on cross-site IdP `POST` callbacks, `samlSSO` runs `/plugins/samlsso/front/acs/{id}` **statelessly** (`session.use_cookies = 0`), validates the response against `glpi_plugin_samlsso_loginstates` (`InResponseTo` + `RelayState`), mints the stateful GLPI session cookie only *after* validation, and uses an **`HTTP 200 OK` `<meta http-equiv="refresh">`** redirect to reset the browser's cross-site request chain before entering GLPI. Both `"Strict"` and `"Lax"` work cleanly (`"Lax"` only differs if you want external email/Teams ticket links to reuse an existing session without a silent SSO bounce).

---

## Step 2: Choose Your TLS Architecture

There are two clean ways to serve GLPI over HTTPS in Docker. Pick **Topology A** (container runs behind Nginx / NGINX Proxy Manager / Traefik / Caddy / Kubernetes Ingress) or **Topology B** (Apache terminates SSL directly inside the GLPI container).

```mermaid
flowchart LR
    subgraph TopologyA["Topology A: TLS-Offloading Reverse Proxy (Most Common)"]
        B1["Browser (HTTPS)"] --> RP["Nginx / Traefik / Caddy"]
        RP -- "HTTP + X-Forwarded-Proto: https" --> C1["glpi/glpi Container (:80)"]
    end
```

```mermaid
flowchart LR
    subgraph TopologyB["Topology B: Direct Container SSL (@andreaPress Pattern)"]
        B2["Browser (HTTPS)"] --> C2["Custom glpi/glpi + Apache SSL (:443)"]
    end
```

---

### Topology A: Behind a Reverse Proxy (Nginx, NPM, Traefik, Caddy, K8s Ingress)

When a reverse proxy terminates HTTPS and forwards plain `HTTP` to the container, three layers must agree that the external connection is actually `https://`:

#### A1. Ensure Your Reverse Proxy Sends `X-Forwarded-*` Headers
* **NGINX Proxy Manager (NPM), Traefik, and Caddy** send `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host`, and `X-Forwarded-Port` automatically out of the box.
* **Standard Nginx** requires explicit `proxy_set_header` lines in your `server` / `location` block:
  ```nginx
  location / {
      proxy_pass http://glpi:80;
      proxy_set_header Host              $host;
      proxy_set_header X-Real-IP         $remote_addr;
      proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto $scheme;
      proxy_set_header X-Forwarded-Port  $server_port;
  }
  ```

#### A2. Configure Symfony `TrustedProxies` in GLPI (`config_db.php`)
Once `session.cookie_secure = On` is enabled in `glpi.ini`, GLPI 11/12's `SessionCheckCookieListener` checks whether Symfony considers the request secure. Because the container receives internal `http://` traffic, Symfony ignores `X-Forwarded-Proto: https` **unless the proxy's IP address is explicitly trusted**, throwing:

> *"The web server is configured to allow session cookies only in a secure context (HTTPS). Therefore, you must access GLPI in a secure context to be able to use it."*

To fix this, edit `<GLPI_CONFIG_DIR>/config_db.php` (inside `/var/glpi/config/config_db.php` on official `glpi/glpi` containers, or `<GLPI_ROOT>/config/config_db.php` on manual installs) and append:

```php
use Symfony\Component\HttpFoundation\Request;

// Replace '172.18.0.0/16' with the static IP or Docker subnet CIDR of your reverse proxy!
Request::setTrustedProxies(
    ['127.0.0.1', '172.18.0.0/16'],
    Request::HEADER_X_FORWARDED_FOR
    | Request::HEADER_X_FORWARDED_HOST
    | Request::HEADER_X_FORWARDED_PORT
    | Request::HEADER_X_FORWARDED_PROTO
);
```

> [!CAUTION]
> **Security Note on `REMOTE_ADDR`:** During quick testing on an isolated network where *only* your reverse proxy can reach port 80 of the container, some administrators temporarily test with `['127.0.0.1', $_SERVER['REMOTE_ADDR'] ?? '127.0.0.1']`. In production, **always pin `setTrustedProxies` to your proxy container's IP or internal Docker network subnet** so untrusted clients cannot spoof `X-Forwarded-For` or `X-Forwarded-Host` headers if container port 80 is ever exposed directly.

#### A3. Enable `Requests Proxied` in `samlSSO` & Verify `url_base`
1. In GLPI, go to **Setup > General > General setup** and confirm **URL of the application** starts with `https://` (e.g., `https://glpi.mysite.com`).
2. Open **Setup > Plugins > samlSSO**, select your IdP, go to the **Transit** tab, and enable **Requests Proxied** (`proxied`).
   * Enabling **Requests Proxied** calls `OneLogin\Saml2\Utils::setProxyVars(true)` so `php-saml` reconstructs the external `https://` URL when validating the SAML `Destination` attribute (preventing *"The response was received at http://... instead of https://..."* in Strict mode) and allows `LoginState` to record validated client IPs from `X-Forwarded-For`.
   * **Built-in Diagnostic Tip:** Hover over the warning/info icon next to **Requests Proxied** on the **Transit** tab — `samlSSO` renders a live **Proxy Environment Diagnostic Popover** showing the exact `HTTP_X_FORWARDED_*`, `HTTPS`, and `SERVER_PORT` headers reaching PHP!

---

### Topology B: Direct Apache SSL Inside the Container (`@andreaPress` Setup)

If you prefer not to run a separate reverse proxy and want Apache inside the container to terminate HTTPS directly on port `443`:

#### 1. `docker-compose.yaml`
```yaml
services:
  glpi:
    build: ./glpi
    restart: "unless-stopped"
    volumes:
      - "./glpi/glpi:/var/glpi:rw"
      - "./glpi/php/conf.d/glpi.ini:/usr/local/etc/php/conf.d/glpi.ini:ro"
      - "./glpi/apache2/glpi-ssl.conf:/etc/apache2/sites-available/glpi-ssl.conf:ro"
      - "./certs:/etc/apache2/certs:ro"
    entrypoint: >
      bash -c "
      a2enmod ssl &&
      a2enmod rewrite &&
      a2ensite glpi-ssl &&
      apache2-foreground
      "
    env_file: .env
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "80:80"
      - "443:443"

  db:
    image: "mysql:8.0"
    restart: "unless-stopped"
    volumes:
      - "./glpi/mysql:/var/lib/mysql"
    environment:
      MYSQL_RANDOM_ROOT_PASSWORD: "yes"
      MYSQL_DATABASE: ${GLPI_DB_NAME}
      MYSQL_USER: ${GLPI_DB_USER}
      MYSQL_PASSWORD: ${GLPI_DB_PASSWORD}
    healthcheck:
      test: mysqladmin ping -h 127.0.0.1 -u $$MYSQL_USER --password=$$MYSQL_PASSWORD
      start_period: 5s
      interval: 5s
      timeout: 5s
      retries: 10
    expose:
      - "3306"
```

#### 2. `./glpi/Dockerfile`
```dockerfile
FROM glpi/glpi:latest

USER root

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        apache2 \
        openssl \
        ca-certificates && \
    a2enmod ssl && \
    a2enmod socache_shmcb && \
    a2enmod rewrite && \
    rm -rf /var/lib/apt/lists/*
```

#### 3. `./.env`
```dotenv
GLPI_DB_HOST=db
GLPI_DB_PORT=3306
GLPI_DB_NAME=glpi_database_name
GLPI_DB_USER=glpi_database_user
GLPI_DB_PASSWORD=glpi_database_password
```

#### 4. `./glpi/apache2/glpi-ssl.conf`
```apache
<VirtualHost *:443>
    ServerName glpi.mysite.com

    DocumentRoot /var/www/glpi/public

    SSLEngine on
    SSLCertificateFile      /etc/apache2/certs/custom_public_bundle.crt
    SSLCertificateKeyFile   /etc/apache2/certs/custom_private.key
    SSLCertificateChainFile /etc/apache2/certs/custom_chainbundle.crt

    <Directory /var/www/glpi/public>
        Require all granted
        AllowOverride All

        RewriteEngine On

        # Redirect all requests to GLPI router, unless file exists
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteRule ^(.*)$ index.php [QSA,L]
    </Directory>

    ErrorLog  ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

<VirtualHost *:80>
    ServerName glpi.mysite.com
    Redirect permanent / https://glpi.mysite.com/
</VirtualHost>
```

---

## Step 3: Container Secret Management & Persistence Caveats

### 1. Never Lose `glpicrypt.key` Across Container Rebuilds
By default (`SP Private Key Source = Database`), `samlSSO` encrypts your SP private key in MySQL/MariaDB using GLPI's master encryption key (`config/glpicrypt.key`).
* On the official `glpi/glpi` image, `/var/glpi` holds persistent configuration and files. **Always mount `/var/glpi` on a persistent volume** and back up `glpicrypt.key`. If a container rebuild generates a brand-new `glpicrypt.key`, GLPI can no longer decrypt previously stored database secrets.

### 2. Cloud-Native / Immutable Alternative: Docker Secrets & K8s Mounts
In GitOps, Docker Swarm, or Kubernetes environments, you do not have to store the SP private key in the database at all! On the **Service provider** tab, change **SP Private Key Source** (`sp_private_key_source`) to:
* **`File on Server` (`file`):** Mount a read-only Docker/Kubernetes secret **outside** the GLPI webroot (for example `/run/secrets/saml_sp_private.key`, readable by `www-data`). `samlSSO` actively blocks paths inside `GLPI_ROOT` to prevent accidental web exposure.
* **`Environment Variable` (`env`):** Inject the PEM private key into an environment variable (e.g., `SAML_SP_PRIVATE_KEY`) and enter the variable name `SAML_SP_PRIVATE_KEY` in the configuration field.
* **Emergency Break-Glass Token via Env:** You can also inject `SAMLSSO_BYPASS_TOKEN` as a container environment variable so administrators can always reach local login via `https://glpi.mysite.com/?bypass=1&token=<secret>` even when **Enforce SSO** is active.

### 3. Persisting Plugin Files & Offline GeoIP Database
* Verify where plugins live in your image (`/var/glpi/marketplace`, `/var/glpi/plugins`, or `/var/www/glpi/plugins`) so `plugins/samlsso` survives image updates — or bake a pinned release ZIP into your custom `Dockerfile`.
* If you run multiple GLPI replicas in Kubernetes, configure **sticky sessions** (cookie affinity) or **Redis PHP sessions** (`session.save_handler = redis`), and run GLPI's CLI cron (`front/cron.php`) on **one** dedicated cron container/CronJob so `cleanSessionSAML` and `updateGeoIP` do not race across replicas.

---

## Related Container Troubleshooting Pages
* **[Troubleshooting: "Session Expired" Error with Docker / Reverse Proxy](Troubleshooting-"Session-Expired"-error-with-Docker-Proxy)**
* **[Container Crashes During SAML Login (`memory_limit`)](Container-crashes-during-SAML-Login)**
