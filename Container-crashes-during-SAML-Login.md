# Container Crashes During SAML Login (PHP Memory Exhaustion)

If your GLPI Docker container suddenly exits, restarts, or returns a `502 Bad Gateway` / blank screen at the exact moment a user returns from your Identity Provider to `/plugins/samlsso/front/acs/{id}`, the culprit is almost always **PHP `memory_limit` exhaustion**.

When this happens, **you will usually find nothing in GLPI's internal logs** (`files/_log/php-errors.log` or `sql-errors.log`) because a PHP Out-Of-Memory Fatal Error terminates the worker process before GLPI's error handler can flush to disk.

---

## Why SAML Login Needs More Than `128M`

1. Your Identity Provider sends a signed (and often encrypted) `SAMLResponse` XML payload to `samlSSO`'s Assertion Consumer Service (`ACS`) endpoint.
2. Directory providers like **Microsoft Entra ID** and **ADFS** frequently include large X.509 certificate chains and dozens or hundreds of group/role claims inside that XML.
3. Canonicalizing and verifying XML-DSig signatures via `onelogin/php-saml` and `robrichards/xmlseclibs` builds DOM trees in memory.
4. Default PHP container images typically ship with `memory_limit = 128M`. When XML canonicalization crosses `128M`, PHP aborts with a Fatal Error.

*(During installation, `samlSSO` checks `ini_get('memory_limit')` and shows a `⚠️ PHP memory_limit is less than 512M` warning linking to this page whenever the limit is below `512M`.)*

---

## How to Verify

Inspect the container's `stdout`/`stderr` stream from the Docker host (outside GLPI):

```bash
docker logs --tail 100 <your-glpi-container-name>
```

Look for a fatal error similar to:
```text
PHP Fatal error: Allowed memory size of 134217728 bytes exhausted (tried to allocate ... bytes) in .../plugins/samlsso/vendor/onelogin/php-saml/...
```

---

## Solution: Increase `memory_limit` to `512M`

### Option A: Official `glpi/glpi` Image (Current Standard)
The official `glpi/glpi` image does **not** read `PHP_INI_*` environment variables. Mount a custom `.ini` file into `/usr/local/etc/php/conf.d/glpi.ini`:

**1. Create `./glpi/php/conf.d/glpi.ini`:**
```ini
memory_limit = 512M
session.cookie_httponly = On
session.cookie_samesite = "Strict" ; or "Lax" (both supported via stateless ACS)
session.cookie_secure = On
```

**2. Mount it in `docker-compose.yaml` and recreate the container:**
```yaml
services:
  glpi:
    image: glpi/glpi:latest
    volumes:
      - "./glpi/glpi:/var/glpi:rw"
      - "./glpi/php/conf.d/glpi.ini:/usr/local/etc/php/conf.d/glpi.ini:ro"
```

```bash
docker compose up -d
```

### Option B: Legacy `glpi-project/glpi` Image or Custom Entrypoints
If you are still running an older image that parses `PHP_INI_*` environment variables:
```yaml
services:
  glpi:
    environment:
      - PHP_INI_memory_limit=512M
```

### Option C: Bare-Metal / VM (PHP-FPM or Apache `mod_php`)
Update `memory_limit = 512M` in `/etc/php/<version>/fpm/php.ini` (or `/etc/php/<version>/apache2/php.ini`) and reload PHP-FPM / Apache:
```bash
systemctl reload php8.3-fpm
```

For full container, cookie, and reverse-proxy setup details, see **[Running samlSSO in Docker, Containers & Behind Reverse Proxies](Enable-samlSSO-inside-Docker-containers)**.
