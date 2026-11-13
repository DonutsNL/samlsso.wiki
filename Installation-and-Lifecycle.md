# Installation, Prerequisites & Lifecycle Operations

This guide covers server prerequisites, installing and upgrading `samlSSO`, what happens automatically during database migrations, and the CLI utilities shipped in `tools/`.

> [!IMPORTANT]
> Running GLPI inside **Docker / Kubernetes** or behind an **SSL-terminating reverse proxy** (Nginx, NGINX Proxy Manager, Traefik, Caddy, HAProxy)? Read **[Docker, Containers & Reverse Proxies](Enable-samlSSO-inside-Docker-containers)** alongside this page — containerized setups require explicit PHP cookie and trusted-proxy configuration.

---

## 1. Server & PHP Prerequisites

Before installing `samlSSO`, verify the following settings on your GLPI web server:

### Required PHP Extensions & Version
* **GLPI:** `11.0.0` through `12.9.99`
* **PHP:** `8.0` minimum (`8.2+` recommended)
* **`ext-simplexml` (`php-xml`):** Hard requirement. Installation aborts if `simplexml` is missing because SAML messages cannot be parsed without it.
* **`ext-openssl`:** Strongly required in practice. While installation allows continuing with a warning if OpenSSL is absent, certificate parsing, signature verification, private-key modulus matching, and the built-in SP certificate generator all depend on OpenSSL.
* **`ext-curl` (optional):** Used only by the optional `updateGeoIP` automatic action to download the offline IP-to-country database over HTTPS.

### PHP Memory Limit (`>= 512M`)
Identity Providers that embed dozens of group claims or X.509 certificates (especially Microsoft Entra ID and ADFS) produce large XML payloads. Canonicalizing and verifying XML signatures in memory via `onelogin/php-saml` and `xmlseclibs` can exceed default `128M` PHP limits and kill the PHP worker mid-login without writing to GLPI's application logs.

Set in `php.ini` (or your PHP-FPM pool / container `.ini` file):
```ini
memory_limit = 512M
```
*(If `memory_limit` is below `512M`, `samlSSO` displays an advisory warning during installation linking to [Container Crashes During SAML Login](Container-crashes-during-SAML-Login).)*

### Session Cookie Settings (Stateless ACS & `SameSite = Strict` / `Lax` Support)
During SAML login, the user's browser leaves GLPI, authenticates on the IdP's domain, and submits a cross-site `HTTP POST` back to GLPI's Assertion Consumer Service (`/plugins/samlsso/front/acs/{id}`).

Modern browsers withhold **both** `SameSite=Strict` and `SameSite=Lax` cookies on cross-site `HTTP POST` callbacks. Rather than weakening cookie security to `SameSite=None`, `samlSSO` is specifically architected to support **`session.cookie_samesite = "Strict"`** (as well as `"Lax"`):
1. **Stateless ACS Entry:** `/plugins/samlsso/front/acs/{id}` and `/plugins/samlsso/front/logout` are registered as stateless paths in GLPI (`session.use_cookies = 0`), so incoming SAML responses never rely on a browser cookie surviving the IdP round-trip.
2. **Database State Correlation:** `Acs` correlates the response directly against `glpi_plugin_samlsso_loginstates` using the SAML `InResponseTo` ID and constant-time `RelayState` flow-token verification.
3. **Stateful Cookie Minting & Chain Reset:** Only *after* the assertion passes cryptographic and state-machine validation does `samlSSO` re-enable cookies (`ini_set('session.use_cookies', 1)`), start a fresh authenticated GLPI session, bind the new `session_id()` to `LoginState`, and return an **`HTTP 200 OK` HTML `<meta http-equiv="refresh">`** page (instead of an `HTTP 302`). Returning `200 OK` resets the browser's cross-site request chain to GLPI's own origin so `SameSite=Strict` cookies are sent cleanly on the redirect into GLPI.

Configure your `php.ini` in line with GLPI's security prerequisites:
```ini
session.cookie_httponly = On
; Both "Strict" and "Lax" are fully supported (avoid "None")
session.cookie_samesite = "Strict"
; Enable cookie_secure whenever users access GLPI over https://
session.cookie_secure = On
```

Choosing between `"Strict"` and `"Lax"`:
* **`"Strict"` (Maximum CSRF Isolation):** Fully supported for SAML login. Keep one standard browser behavior in mind: when an *already logged-in* user clicks a deep link to a GLPI ticket (`https://glpi.example.com/front/ticket.form.php?id=42`) from an external app (email, Teams, Slack), the browser withholds the existing `Strict` cookie on that initial cross-site `GET`. With `samlSSO`, `LoginFlow` captures the target ticket URL in `LoginState` — if **Enforce SSO** is enabled, GLPI silently bounces through your IdP and lands straight on Ticket `#42` (or shows the SSO login button once if Enforce SSO is off). *(Note: `setup.php` currently still prints a harmless legacy install-time notice when `Strict` is set; you can safely keep `Strict` enabled.)*
* **`"Lax"` (Seamless External Deep Links):** Also supported by GLPI Core and `samlSSO`; sends an already-established GLPI session cookie immediately when clicking top-level `GET` links from email or chat clients without re-triggering SSO.
* **Match `session.cookie_secure` to your external HTTPS URL:** Whenever users browse `https://glpi.example.com`, set `session.cookie_secure = On` (and configure `TrustedProxies` if running behind a reverse proxy).

### GLPI Base Application URL
Verify **Setup > General > General setup > URL of the application** (`$CFG_GLPI['url_base']`).
* `samlSSO` derives your **Service Provider Entity ID**, **AcsUrl**, **SloUrl**, and **MetaUrl** directly from this value at runtime.
* It must be the **publicly reachable FQDN and scheme** (e.g., `https://glpi.example.com`), never `http://localhost` or an internal container IP.

---

## 2. Installation Methods

### Option A: GLPI Marketplace
1. Sign in to GLPI as a `super-admin`.
2. Navigate to **Setup > Plugins** and open the **Marketplace** tab.
3. Search for **samlSSO** (or **GLPI SAML**), click **Install**, and then click **Enable**.

### Option B: Teclib Hosted Environments (GLPI Network Cloud)
`samlSSO` is officially supported by Teclib ([official plugin requirements](https://glpi-plugins.readthedocs.io/en/latest/saml/requirements.html)). Because GLPI Network Cloud restricts arbitrary plugin uploads, open a request through your standard Teclib support channel if `samlSSO` is not yet visible or enabled on your hosted instance.

### Option C: Manual ZIP / Release Archive Installation
1. Download the latest release archive (`samlsso-x.y.z.zip`) from [GitHub Releases](https://github.com/DonutsNL/samlsso/releases). *(Release ZIPs already bundle production `vendor/` dependencies — you do **not** need Composer unless installing from a raw `git clone`.)*
2. Extract the archive into `<GLPI_ROOT>/plugins/samlsso`:
   ```bash
   unzip samlsso-1.3.2.zip -d /var/www/glpi/plugins/
   chown -R www-data:www-data /var/www/glpi/plugins/samlsso
   ```
   *(If you cloned the git source repository directly instead of using a release ZIP, run `composer install --no-dev -o` inside `plugins/samlsso`.)*
3. In GLPI, go to **Setup > Plugins**, locate **samlSSO**, click **Install**, and click **Enable**.

---

## 3. Upgrading `samlSSO`

1. Back up your current IdP profiles first: open **Setup > Plugins > samlSSO**, click **Backup / Restore** in the top-right corner, and click **Download Backup**.
   *(Note: for security, JSON backups omit database-stored SP private keys — keep a copy of your private keys in your password vault if you ever need a full disaster-recovery restore, though normal in-place upgrades preserve your encrypted keys in the database.)*
2. Replace the files in `<GLPI_ROOT>/plugins/samlsso/` (or click **Update** in the GLPI Marketplace).
3. Go to **Setup > Plugins** and click **Upgrade** / **Install** if prompted, then ensure the plugin is **Enabled**.
4. **Twig & Routing Cache Reset:** During `plugin_samlsso_install()`, `samlSSO` automatically invokes GLPI's `CacheManager::resetAllCaches()`. However, if file-permission differences between CLI and web-server users leave stale Twig templates or routes cached, ask your server administrator to run GLPI's cache clear as the web-server user:
   ```bash
   sudo -u www-data php /var/www/glpi/bin/console cache:clear
   ```

---

## 4. Behind the Scenes: Install, Sanity Checks & Uninstall

Understanding what `samlSSO` does during lifecycle events helps avoid surprises during upgrades or migrations:

* **Deterministic Table & Cron Creation:** `hook.php` installs all plugin components in strict dependency order (`Config` -> `Exclude` -> `LoginState` -> `ClaimMap` -> `ObservedClaim` -> `CronTask`) and flushes schema changes cleanly via GLPI's `Migration` API.
* **Automatic Private Key Encryption Migration:** If an older installation stored a plaintext PEM `sp_private_key` in `glpi_plugin_samlsso_configs` (with `sp_private_key_source = 'db'`), the installer automatically encrypts it in-place using GLPI's native `GLPIKey` (`config/glpicrypt.key`).
* **Post-Install `SanityChecker` Protection:** Immediately after creating/updating tables, `SanityChecker::check()` verifies every required table and column against the expected schema. If a database permission error or interrupted migration left the schema incomplete, `samlSSO` **displays the exact `❌` error banner and automatically deactivates itself** rather than leaving GLPI's login hook in a broken state.
* **Safe Uninstall Behavior:** Clicking **Uninstall** in GLPI:
  1. Unregisters the plugin's automatic actions (`cleanSessionSAML` and `updateGeoIP`).
  2. Drops child tables in reverse dependency order (`ObservedClaim`, `ClaimMap`, `LoginState`, `Exclude`).
  3. **Wipes `sp_private_key` values first**, creates a GLPI backup table (`backup_glpi_plugin_samlsso_configs`) via `$migration->backupTables()`, and drops `glpi_plugin_samlsso_configs`.
  > [!CAUTION]
  > Do not repeatedly run **Uninstall -> Install -> Uninstall** expecting `backup_glpi_plugin_samlsso_configs` to keep your original settings — the second uninstall will overwrite the backup table with the newly created empty table. Always download a JSON backup from the UI before uninstalling.

---

## 5. Included CLI Tools (`plugins/samlsso/tools/`)

Administrators with shell access have several helper scripts inside `<GLPI_ROOT>/plugins/samlsso/tools/`:

| Tool | Purpose & Usage |
| :--- | :--- |
| `tools/generateCert.sh` | Interactive Linux helper that checks available system entropy and runs `openssl req -x509 -newkey rsa:4096 ... -sha256 -days 365 -nodes` to output `key.pem` and `cert.pem`. *(You can also generate RSA or ECDSA certificates directly inside the **Service provider** tab UI without CLI access.)* |
| `tools/update_geoip.php` | Manually triggers an HTTPS download and atomic update of the offline IP-to-country database used to display country flags in the **Logging** tab: `php plugins/samlsso/tools/update_geoip.php`. |
| `tools/reinstall.php` | **Destructive reset utility (dev/staging recovery only):** Drops all `samlSSO` tables in reverse dependency order, reinstalls them cleanly, and validates column integrity: `php plugins/samlsso/tools/reinstall.php`. **Never run in production without a JSON backup**, as it wipes all IdP configurations. |

Need to apply an emergency security update to `onelogin/php-saml` or `robrichards/xmlseclibs` between plugin releases? See **[Updating OneLogin & XML Libraries Manually](Manually-update-OneLogin-and-related-libraries)**.
