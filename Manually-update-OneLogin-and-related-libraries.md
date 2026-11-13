# Manually Updating Composer Libraries (`onelogin/php-saml` & `xmlseclibs`)

Every `samlSSO` release ZIP already bundles tested production libraries inside `plugins/samlsso/vendor/` — you **do not** need Composer for normal installations or upgrades.

However, if an upstream security advisory (CVE) or bugfix is published in `onelogin/php-saml` or `robrichards/xmlseclibs` before the next `samlSSO` release hits the GLPI Marketplace, you can inspect, audit, and update the bundled libraries yourself using **Composer**.

---

## 1. What Lives Inside `plugins/samlsso/vendor/`?

`samlSSO` declares a single direct production dependency in `plugins/samlsso/composer.json`:

```json
"require": {
    "php": ">=8.0.0",
    "onelogin/php-saml": "^4.2"
}
```

Depending on the resolved `4.x` version of `onelogin/php-saml`, Composer manages the following runtime chain inside `vendor/`:

| Package | Role in `samlSSO` |
| :--- | :--- |
| **`onelogin/php-saml`** | Core SAML 2.0 protocol toolkit (`Auth`, `Settings`, `Response`, `Utils`, metadata & SLO builders). Constrained to `^4.2` (`>=4.2.0 <5.0.0`) so Composer installs minor/patch updates without jumping to breaking major versions. |
| **`robrichards/xmlseclibs`** | Transitive XML-DSig signature verification and XML-Enc decryption library required by `onelogin/php-saml` (`3.1.x` on `php-saml <= 4.3.x`; `4.0.x` on `php-saml >= 4.4.0`). |
| **`phpseclib/phpseclib` & `paragonie/*`** | Transitive cryptographic & constant-time encoding helpers automatically installed alongside `robrichards/xmlseclibs 4.0+`. |

---

## 2. Checking Installed Versions & Auditing for CVEs (Read-Only)

Before changing anything, navigate to `<GLPI_ROOT>/plugins/samlsso` (or `/var/glpi/marketplace/samlsso` if installed via the GLPI Marketplace) and run these read-only Composer checks:

```bash
cd /var/www/glpi/plugins/samlsso

# 1. List currently installed library versions
composer show

# 2. Compare installed versions against the latest releases on Packagist
composer show --latest

# 3. Check Packagist's security advisory database for known CVEs
composer audit

# 4. Preview exactly what an update WOULD install/upgrade without modifying disk
composer update --dry-run --no-dev
```

How to read `composer show --latest`:
* `=` (**Green**): Installed version is already the latest available.
* `!` (**Yellow/Red**): A newer patch or minor version is available within `composer.json` constraints (safe to update via `composer update --no-dev -o`).
* `~` (**Yellow**): A newer major version exists upstream (handled automatically if `onelogin/php-saml` widens its transitive constraint, such as `xmlseclibs 3.x -> 4.x`).

---

## 3. Option A: Updating In-Place on a Linux VM / Bare-Metal Server

If Composer (`2.2+`) is installed on your GLPI server (see [Official Composer Installation](https://getcomposer.org/download/)):

### Step 1: Back Up Current `vendor/` for Instant Rollback
```bash
cd /var/www/glpi/plugins/samlsso
cp -a vendor vendor.bak
```

### Step 2: Run Composer as the Web-Server User
Always run Composer as your web-server account (`www-data` on Debian/Ubuntu, `apache` on RHEL/Rocky, `nginx` on Alpine) — **never as `root`** — so PHP-FPM/Apache retains read access and Composer does not warn about superuser execution:

```bash
sudo -u www-data composer update --no-dev -o
```

*(If you only want to target `onelogin/php-saml` and its transitive tree explicitly, always include `-W` / `--with-all-dependencies` so newly added transitive packages like `phpseclib` are allowed to resolve: `sudo -u www-data composer update onelogin/php-saml -W --no-dev -o`.)*

**What each flag does:**
* `--no-dev`: Skips development/testing packages (such as `phpunit`), keeping production disk footprint and attack surface minimal.
* `-o` (`--optimize-autoloader`): Compiles PSR-4 lookups into a fast static classmap for production performance.
* `-W` (`--with-all-dependencies`): Permits Composer to upgrade or add transitive dependencies required by the updated package.

### Step 3: Verify & Reload PHP OPcache (If Applicable)
1. Confirm the updated versions and clean audit status:
   ```bash
   composer show
   composer audit
   ```
2. **Important for hardened PHP servers:** If your `php.ini` sets `opcache.validate_timestamps = 0`, PHP workers will keep serving cached bytecode from the old `vendor/` files (or crash on mixed class definitions) until you reload PHP-FPM / Apache:
   ```bash
   systemctl reload php8.3-fpm   # or: systemctl reload apache2
   ```
3. Test a full SAML login in a private/incognito browser window. Once verified, remove the backup folder:
   ```bash
   rm -rf vendor.bak
   ```
   *(Need to roll back immediately? Run `rm -rf vendor && mv vendor.bak vendor` and reload PHP-FPM.)*

---

## 4. Option B: Air-Gapped / Hardened Servers Without Composer

Production servers often omit `composer`, `git`, and outbound internet access to `packagist.org` / `api.github.com`. In that case, build the updated `vendor/` directory on an internet-connected build host or workstation:

1. Copy your `plugins/samlsso/` directory to your build machine and `cd` into it.
2. **Match the Production PHP Version (Prevent `platform_check.php` 500 Errors):**
   If your workstation runs a newer PHP version (e.g., PHP `8.4`) than your production GLPI server (e.g., PHP `8.2`), pin the target PHP runtime before updating so Composer never resolves packages or generates a `vendor/composer/platform_check.php` requiring a newer PHP version than production runs:
   ```bash
   composer config platform.php 8.2.0
   composer update --no-dev -o
   composer audit
   ```
   *(Optional: run `composer config --unset platform.php` afterward if you want `composer.json` untouched, followed by `composer dump-autoload --no-dev -o`.)*
3. Copy the newly generated `vendor/` directory (and `composer.lock`) to your production GLPI server, replacing `<GLPI_ROOT>/plugins/samlsso/vendor/` atomically:
   ```bash
   # On the production GLPI server:
   cd /var/www/glpi/plugins/samlsso
   mv vendor vendor.bak && mv vendor.new vendor
   chown -R www-data:www-data vendor
   ```
4. Reload PHP-FPM / Apache if OPcache timestamp validation is disabled, test SAML login, and remove `vendor.bak`.

---

## 5. Option C: Updating Inside Docker / Kubernetes (`glpi/glpi`)

* **Persistent Plugin Volume (`/var/glpi/plugins` or `/var/glpi/marketplace`):**
  If `samlsso` lives on a mounted host/PVC volume and your container image does not include `composer`, you can update the volume cleanly using the official ephemeral `composer:2` image without installing anything inside the GLPI container:
  ```bash
  docker run --rm \
    -u "$(stat -c '%u:%g' ./glpi/glpi/plugins/samlsso)" \
    -v "$(pwd)/glpi/glpi/plugins/samlsso:/app" \
    -w /app \
    composer:2 update --no-dev -o --ignore-platform-reqs
  ```
  *(Pass `--ignore-platform-reqs` only when the `composer:2` helper container runs a slightly newer PHP 8.x minor version than your `glpi/glpi` container, since `samlSSO`'s dependency tree supports all PHP `8.0+` runtimes.)*

* **Immutable Custom `Dockerfile` Builds:**
  If you bake `plugins/samlsso` into a custom Docker image, run Composer in a build stage so `composer` itself is never left in the final runtime image:
  ```dockerfile
  FROM composer:2 AS samlsso-vendor
  WORKDIR /build
  COPY plugins/samlsso/composer.json ./
  RUN composer update --no-dev -o --no-interaction --no-scripts

  FROM glpi/glpi:latest
  COPY plugins/samlsso /var/www/glpi/plugins/samlsso
  COPY --from=samlsso-vendor /build/vendor /var/www/glpi/plugins/samlsso/vendor
  ```

---

## 6. Guardrail: Do Not Force Major Version Bumps in `composer.json`

Keep `"onelogin/php-saml": "^4.2"` as shipped in `composer.json`. Do **not** manually edit `composer.json` to force an untested major upgrade (such as a future `^5.0`), as major upstream versions alter constructor signatures, strict-mode defaults, and `xmlseclibs` constants verified by `samlSSO`'s `RegressionTest` suite.
