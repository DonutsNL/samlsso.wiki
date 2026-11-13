# Timeouts, Clock Synchronization & Secret Management

Two of the subtlest areas in any SAML deployment are **time** (handshake timeouts vs. session timeouts vs. server clock skew) and **cryptographic secret storage**. This page explains the exact design boundaries `samlSSO` enforces for both.

---

## 1. Two Different Timeouts — Who Owns What?

On the **Security** tab of every IdP configuration, you will see two timeout fields side by side: **Request Expiry Timeout** (editable) and **GLPI Session Inactivity Timeout** (read-only). They govern two completely separate phases of a user's lifecycle:

```mermaid
flowchart LR
    A["1. AuthnRequest Sent (Phase 2)"] -- "Governed by samlSSO: Request Timeout (default 15m)" --> B["2. ACS Validation Complete (Phase 4)"]
    B -- "Governed 100% by GLPI Core: session.gc_maxlifetime" --> C["3. Active Authenticated GLPI Session"]
```

### A. SAML Handshake Window: `Request Timeout` (`request_timeout`)
* **Default:** `15` minutes (configurable per IdP on the **Security** tab).
* **What it covers:** Only the unauthenticated window between GLPI dispatching an `AuthnRequest` (`Phase 2`) and the browser returning a valid `SAMLResponse` to `/plugins/samlsso/front/acs/{id}`.
* **Why it exists:** If a user opens a login prompt on Friday afternoon, leaves the IdP MFA prompt sitting open all weekend, and finishes it Monday morning, an unbounded pending state should not still be redeemable.
* **What happens when it expires:** `Acs` marks the state `Phase 7 (Timed Out)`, queues a clear notification message explaining the login attempt timed out, and redirects the browser to **`/index.php?noAuto=1`** so the user lands cleanly on the login page instead of entering an infinite auto-redirect loop.

### B. Authenticated Session Lifetime: GLPI Core (`session.gc_maxlifetime`)
* **Where it is shown:** Read-only informational field on `samlSSO`'s **Security** tab.
* **Why it is read-only:** Once `samlSSO` completes SAML authentication (`Phase 4`) and hands the user session over to GLPI Core, **GLPI Core owns session inactivity 100%**. Duplicating a parallel inactivity timer inside a plugin causes premature logouts during background AJAX/notification polling or conflicts with GLPI's "Remember me" tokens.
* **How to change your GLPI session lifetime:** Adjust `session.gc_maxlifetime` in your server's `php.ini` (for example, `session.gc_maxlifetime = 28800` for 8 hours). `samlSSO` automatically reads `ini_get('session.gc_maxlifetime')` and displays the active value in minutes.

---

## 2. Single Clock Authority & Timezone Diagnostics

SAML assertions carry strict UTC timestamps (`IssueInstant`, `NotBefore`, `NotOnOrAfter`), while `LoginState` tracks `loginTime` and `lastClickTime`.

### How `samlSSO` Avoids Split-Clock Bugs
In containerized or multi-tier environments, the PHP container and the MySQL/MariaDB server are often configured in different timezones (e.g., `Europe/Amsterdam` on PHP vs. `UTC` on RDS/MariaDB).
* To prevent false handshake timeouts or premature cron purges, `samlSSO` uses **PHP's runtime clock (`time()` / `date('Y-m-d H:i:s')`) as the single time authority** across `LoginFlow`, `Acs`, `LoginState`, and `CronTask::cronCleanSessionSAML()` — never mixing PHP timestamps with SQL `NOW()` or `UTC_TIMESTAMP()`.

### Reading the Timezone Diagnostic Popover
Even though `samlSSO` insulates its own state table from SQL timezone drift, **your server's system clock (NTP) must still be accurate to within a couple of minutes of real UTC time**, or `onelogin/php-saml` will reject incoming IdP assertions as *"Assertion expired"* or *"Assertion not yet valid"*.

On the **Security** tab, look for the diagnostic icon next to **Request Timeout**:
* Hovering or clicking it opens a sanitized **Timezone Synchronization Table** comparing your **PHP Timezone**, **Database Session/Global Timezone**, and **GLPI Timezone** side by side so you can spot misalignments immediately without cluttering the form.

---

## 3. Cryptographic Secret Management

`samlSSO` handles three types of sensitive secrets: **SP Private Keys**, **Certificate Keypairs**, and **Emergency Bypass Tokens**.

### A. Four Ways to Store Your SP Private Key (`sp_private_key_source`)
On the **Service provider** tab, you can choose where GLPI loads your SP Private Key at runtime:

| Storage Mode | How It Works | Best For |
| :--- | :--- | :--- |
| **`Database` (`db`)** *(Default)* | When you paste a PEM private key and click **Save**, `samlSSO` encrypts it using GLPI's native `GLPIKey` (`config/glpicrypt.key`) before writing to `glpi_plugin_samlsso_configs`. The textarea stays blank on subsequent loads so the secret is never echoed back into HTML, search results, or GLPI history logs. | Standard VM / bare-metal deployments and Marketplace installs. |
| **`File on Server` (`file`)** | Stores only a filesystem path (e.g., `/etc/glpi/secrets/saml_sp.key` or `/run/secrets/saml_sp.key`) in the database and reads the PEM file dynamically at runtime. **Security check:** `samlSSO` rejects any path located inside `GLPI_ROOT` so you can never accidentally place a private key inside a web-servable folder! | Docker Secrets, Kubernetes Secret volume mounts, HashiCorp Vault Agent, or strict PCI/ISO environments. |
| **`Environment Variable` (`env`)** | Stores only the variable name (e.g., `SAML_SP_PRIVATE_KEY`) in the database and resolves `getenv('SAML_SP_PRIVATE_KEY')` at runtime. | Stateless 12-factor containers and PaaS deployments. |
| **`PHP Constant` (`define`)** | Stores only the constant name (e.g., `SAML_SP_KEY_CONSTANT`) defined in `<GLPI_CONFIG_DIR>/local_define.php` or `config_db.php`. | Hardened multi-tenant PHP setups managed via Ansible/Puppet/Chef. |

### B. Built-in NIST-Compliant SP Keypair Generator
When you create a new IdP configuration, it starts with a placeholder example certificate (`withlove.from.donuts.nl`). **Never use the example certificate in production** — `samlSSO` highlights a warning banner on the **Service provider** tab whenever it is still active.

Click **Generate Keypair** (or **Generate Certificate & Key**) on the **Service provider** tab to generate a fresh self-signed certificate and matching private key directly in your browser/server via OpenSSL, enforcing modern cryptographic minimums:
* **RSA:** `2048`, `3072`, or `4096` bits *(keys `< 2048` bits are rejected)*
* **ECDSA:** NIST `prime256v1` (`P-256`), `secp384r1` (`P-384`), or `secp521r1` (`P-521`)
* **Signature Digest:** `SHA-256`, `SHA-384`, or `SHA-512` *(SHA-1 and MD5 are prohibited)*

> [!TIP]
> **Copy-Paste Hygiene (No `\r` Carriage Returns / Headers Intact):** Both **SP Certificate** and **IdP Certificate** expect standard PEM blocks including `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----`. `samlSSO` validates that the SP Private Key's cryptographic modulus matches the SP Certificate and flags expired or not-yet-valid certificates inline.

### C. Why JSON Backups Omit Database Private Keys
When you click **Backup / Restore -> Download Backup** on the main `samlSSO` list screen, `samlSSO` exports every IdP setting and every Claim Mapping row into `samlsso_backup_YYYYMMDD_HHMMSS.json` — **except raw `sp_private_key` secrets**.
* This ensures that downloading a configuration backup to troubleshoot or migrate between staging and production never leaks private cryptographic keys onto an administrator's laptop Downloads folder.
* After restoring a JSON backup onto a fresh server (if you use `Database` key storage), simply open the **Service provider** tab and paste your vaulted private key (or generate a new keypair and upload the new public certificate to your IdP). If you use `file`, `env`, or `define`, `sp_private_key_source` is preserved in the backup.
