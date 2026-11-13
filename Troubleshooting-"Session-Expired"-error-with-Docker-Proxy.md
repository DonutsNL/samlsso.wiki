# Troubleshooting "Session Expired" & HTTPS Cookie Errors Behind a Docker / Reverse Proxy

If GLPI runs behind a TLS-terminating reverse proxy (Nginx, NGINX Proxy Manager, Traefik, Caddy, HAProxy, or Kubernetes Ingress) and users hit any of these symptoms during SAML login:

* **"Session Expired"**, **"Invalid CSRF token"**, or a redirect back to `/index.php?error=3` right after authenticating at the IdP
* **"GLPI did not expect an assertion from this IdP"** on every login attempt
* **"The web server is configured to allow session cookies only in a secure context (HTTPS)"** immediately upon opening GLPI
* **"The response was received at `http://...` instead of `https://...`"** (`Destination validation failed`)

the root cause is a **"split-brain" HTTPS scheme** between your reverse proxy and PHP/GLPI.

---

## Why This Happens

```mermaid
sequenceDiagram
    actor Browser as User Browser
    participant Proxy as Reverse Proxy (HTTPS)
    participant GLPI as GLPI Container (HTTP :80)

    Browser->>Proxy: GET https://glpi.example.com (TLS)
    Proxy->>GLPI: GET http://glpi-container:80 (Plain HTTP)
    Note over GLPI: Sees plain HTTP unless proxy headers are trusted!
```

1. **Cookie / HTTPS Scheme Mismatch After Stateless ACS Handoff:** `samlSSO`'s `/plugins/samlsso/front/acs/{id}` endpoint runs **statelessly** (correlating the SAML response in the database rather than relying on a cookie during the IdP `POST`), then mints a fresh GLPI session cookie and issues an `HTTP 200 OK` `<meta http-equiv="refresh">` redirect into GLPI so both `SameSite="Strict"` and `SameSite="Lax"` work natively. However, if `session.cookie_secure` does not match the perceived scheme (or `SameSite="None"` was set without `Secure`, or load-balanced container replicas do not share PHP session storage), the newly minted GLPI cookie is rejected or lost on the `<meta refresh>` navigation into GLPI — triggering `/index.php?error=3` (*Session Expired*).
2. **Untrusted Reverse Proxy in Symfony (`SessionCheckCookieListener`):** When you enable `session.cookie_secure = On` in PHP, GLPI 11/12's Symfony kernel refuses to serve requests if it believes the connection is plain `http://` — *even if your proxy sends `X-Forwarded-Proto: https`* — until you register your proxy IP via `Request::setTrustedProxies()`.
3. **SAML `Destination` Scheme Mismatch:** `onelogin/php-saml` compares `Destination="https://glpi.example.com/..."` inside the SAML XML against PHP's perceived `http://` URL unless **Requests Proxied** is enabled in `samlSSO`.

---

## Complete 4-Part Fix

### 1. Set Hardened HTTPS Session Cookies in PHP
On the official `glpi/glpi` Docker image (note: legacy `PHP_INI_*` environment variables are no longer supported; mount a `.ini` file at `/usr/local/etc/php/conf.d/glpi.ini` instead):

```ini
; /usr/local/etc/php/conf.d/glpi.ini
session.cookie_httponly = On
session.cookie_samesite = "Strict" ; "Lax" is also supported (avoid "None")
session.cookie_secure = On
memory_limit = 512M
```

### 2. Forward `X-Forwarded-*` Headers from Your Proxy
Ensure your reverse proxy sends `X-Forwarded-Proto: https`, `X-Forwarded-Host`, `X-Forwarded-Port`, and `X-Forwarded-For`. *(NGINX Proxy Manager, Traefik, and Caddy send these automatically; for raw Nginx, see the snippet in [Docker, Containers & Reverse Proxies](Enable-samlSSO-inside-Docker-containers).)*

### 3. Trust Your Proxy IP in GLPI (`config_db.php`)
To prevent GLPI's `SessionCheckCookieListener` from blocking logins with *"allow session cookies only in a secure context (HTTPS)"*, append your reverse proxy's IP or internal Docker subnet CIDR to `<GLPI_CONFIG_DIR>/config_db.php` (e.g., `/var/glpi/config/config_db.php`):

```php
use Symfony\Component\HttpFoundation\Request;

// Replace '172.18.0.0/16' with your reverse proxy's static IP or Docker network CIDR
Request::setTrustedProxies(
    ['127.0.0.1', '172.18.0.0/16'],
    Request::HEADER_X_FORWARDED_FOR
    | Request::HEADER_X_FORWARDED_HOST
    | Request::HEADER_X_FORWARDED_PORT
    | Request::HEADER_X_FORWARDED_PROTO
);
```

### 4. Enable `Requests Proxied` in `samlSSO`
1. In GLPI, check **Setup > General > General setup > URL of the application** and confirm it is `https://glpi.example.com`.
2. Go to **Setup > Plugins > samlSSO**, edit your IdP, open the **Transit** tab, enable **Requests Proxied**, and click **Save**.
3. Hover over the indicator icon next to **Requests Proxied** to inspect the live **Proxy Environment Diagnostic Popover** and confirm `HTTP_X_FORWARDED_PROTO` shows `https`.
