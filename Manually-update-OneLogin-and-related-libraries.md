# Manually Updating OneLogin (`php-saml`) & XML Security Libraries

`samlSSO` relies on two battle-tested upstream cryptographic libraries bundled inside `plugins/samlsso/vendor/`:
* **`onelogin/php-saml`:** SAML 2.0 protocol handling, routing bindings, and assertion validation.
* **`robrichards/xmlseclibs`:** XML-DSig digital signature verification and XML-Enc decryption.

Release ZIPs already ship tested versions of both libraries. However, if an urgent upstream CVE patch is published before a new `samlSSO` release package hits the GLPI Marketplace, you can update them in minutes using Composer.

---

## Option A: Direct Update on the Server (Composer Installed)

1. Verify Composer is installed:
   ```bash
   composer --version
   ```
   *(If Composer is not installed, see the [official Composer installation guide](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-macos) or use **Option B** below.)*

2. Navigate to the `samlSSO` plugin directory:
   ```bash
   cd /var/www/glpi/plugins/samlsso
   ```

3. Update the production SAML & XML libraries without installing dev-only packages, and optimize the PSR-4 autoloader:
   ```bash
   sudo -u www-data composer update onelogin/php-saml robrichards/xmlseclibs --no-dev -o
   ```
   *(Or run `composer update --no-dev && composer dump-autoload -o` and restore ownership with `chown -R www-data:www-data vendor/ composer.lock`.)*

4. Verify the installed library versions:
   ```bash
   composer show
   ```

---

## Option B: Air-Gapped / Hardened Production Server (No Composer on Web Host)

If your production GLPI server or container image intentionally omits `composer` and `git`:

1. On a workstation or CI runner running the **same major/minor PHP version** as your GLPI server, extract your current `samlsso` plugin folder.
2. Run inside that folder:
   ```bash
   composer update onelogin/php-saml robrichards/xmlseclibs --no-dev -o
   ```
3. Copy the updated `plugins/samlsso/vendor/` directory and `composer.lock` onto your GLPI server (replacing the existing `plugins/samlsso/vendor/` folder) and ensure files are readable by your web-server user (`www-data` / `apache`).
