# Troubleshooting Playbook

When a SAML sign-in fails, start with two built-in diagnostic tools before guessing:

1. **Check the `Logging` Tab (`Setup > Plugins > samlSSO > <IdP> > Logging`):** Look at the **Phase** badge and click the terminal icon under **Trace** to see the exact step where the handshake stopped.
2. **Temporarily Enable `Debug` (`General` tab) & Check GLPI Log Files:**
   * By default (`Debug = Off`), `samlSSO` shows end users a generic error screen and redacts sensitive XML payloads in logs to protect PII.
   * Toggle **Debug = On** temporarily while testing to see exact `onelogin/php-saml` validation messages on screen and inside:
     * `<GLPI_LOG_DIR>/samlsso-errors.log` *(protocol, assertion, and state errors)*
     * `<GLPI_LOG_DIR>/samlssoevents.log` *(blocked enforcement attempts, bypass logins, cron purges)*
     * *(Remember to turn **Debug** back **Off** once resolved, since `Debug = On` also exposes `MetaUrl`.)*

---

## Quick Symptom-to-Fix Matrix

| Symptom / Error Message | Root Cause | Exact Fix |
| :--- | :--- | :--- |
| **"Session Expired"**, **"Invalid CSRF token"**, or redirect to `/index.php?error=3` | Stateful GLPI session cookie minted after ACS validation is rejected/lost on `<meta refresh>` due to HTTPS proxy split-brain (`cookie_secure` vs `http://`), `SameSite=None` without `Secure`, or unshared multi-pod PHP sessions | Set `session.cookie_secure = On`, `session.cookie_httponly = On`, `session.cookie_samesite = "Strict"` (or `"Lax"`), and configure `TrustedProxies`. See [Proxy Cookie Fix](Troubleshooting-"Session-Expired"-error-with-Docker-Proxy). |
| **"The web server is configured to allow session cookies only in a secure context (HTTPS)"** | `session.cookie_secure = On` is set behind an HTTP reverse proxy, and Symfony does not trust `X-Forwarded-Proto` | Add `Request::setTrustedProxies(...)` in `config/config_db.php`. See [Docker, Containers & Reverse Proxies](Enable-samlSSO-inside-Docker-containers). |
| **Container crashes / restarts / `502 Bad Gateway` during login** (nothing in GLPI logs) | PHP `memory_limit` (`128M`) exhausted while verifying large XML assertions | Increase `memory_limit = 512M` in `php.ini` / `/usr/local/etc/php/conf.d/glpi.ini`. See [Container Crashes](Container-crashes-during-SAML-Login). |
| **"The response was received at `http://...` instead of `https://...`"** (`Destination validation failed`) | SSL-offloading proxy forwards internal `http://` to GLPI while IdP signed `Destination="https://..."` | 1) Enable **Requests Proxied** on `samlSSO`'s **Transit** tab (*not* `Relax Destination Validation`).<br>2) Ensure proxy sends `X-Forwarded-Proto: https` and `X-Forwarded-Port: 443`.<br>3) Set GLPI's **URL of the application** to `https://...`. |
| **`Invalid audience for this Response (expected 'https://glpi.../', got 'https://glpi...')`** | SP `Entity ID` configured in the IdP is missing GLPI's trailing slash `/` | Update the IdP's **Identifier / Audience URI (SP Entity ID)** to include the trailing slash (`https://glpi.example.com/`), matching GLPI's **Service provider > Entity ID** verbatim. |
| **`Invalid issuer in the Assertion/Response`** | `Identity provider > ENTITY ID` in GLPI differs slightly from `<saml:Issuer>` (e.g., `https://` typed instead of `http://` for Okta/ADFS, or missing trailing `/` for Entra ID) | Copy the exact Issuer URI verbatim (`http://www.okta.com/...` for Okta, `http://<adfs>/adfs/services/trust` for ADFS, `https://sts.windows.net/<id>/` for Entra ID). |
| **`The Message of the Response is not signed`** or **`The Assertion of the Response is not signed`** | Mismatch between what layer the IdP signs (`<Response>` vs `<Assertion>`) and GLPI's Inbound Security toggles | Entra ID, Okta, ADFS, and default Google Workspace sign `<Assertion>` only (`Require Signed Assertions = On`, `Require Signed Messages = Off`). In Google Workspace, checking *"Signed response"* signs **only** `<Response>` — uncheck it or flip the two toggles. See [`php-saml` Dependencies](PhpSaml-Configuration-and-Dependencies). |
| **`No signature found. SAML Response rejected`** | IdP emitted a completely unsigned SAML response (common on fresh Authentik SAML Providers) | Select a **Signing Certificate** and enable **Sign assertions** in your IdP (e.g., Authentik *Advanced protocol settings*). `php-saml` always rejects unsigned responses even if `Strict = Off`. |
| **`Private Key is required in order to decrypt the assertion`** (`PRIVATE_KEY_NOT_FOUND`) | IdP is encrypting `<EncryptedAssertion>` or `<EncryptedID>`, but GLPI has no `SP Private Key` matching the cert uploaded to the IdP | Generate an SP keypair on GLPI's **Service provider** tab, save, and upload that exact public **SP Certificate** to your IdP's *Encryption* setting (or disable assertion encryption at the IdP). |
| **`Encrypted attributes are not supported`** | IdP (PingFederate / Shibboleth / ADFS) encrypted individual `<EncryptedAttribute>` tags instead of the whole assertion | Configure the IdP to use **Whole Assertion Encryption** (`<EncryptedAssertion>`) rather than per-attribute encryption. |
| **"SP private key does not match certificate modulus"** | The **SP Certificate** and **SP Private Key** on the **Service provider** tab belong to two different keypairs (or key has a passphrase) | Click **Generate Keypair** on the **Service provider** tab (or generate an unencrypted `-nodes` pair via OpenSSL below) and save both together, then re-upload the public SP Certificate to your IdP if signing/encryption is used. |
| **`<error>Invalid id or metadata not exposed.</error>`** at `/front/meta/{id}` | `MetaUrl` is disabled by default for security when **Debug** is `Off` | Copy `Entity ID`, `AcsUrl`, and `SloUrl` manually from the **Service provider** tab, or enable **Debug** temporarily while your IdP imports metadata. |
| **"GLPI did not expect an assertion from this IdP"** | Browser refreshed `/front/acs/{id}` (re-submitting a consumed state), wrong `{idpId}` in ACS URL, or a static IdP `Default RelayState` overwrote `samlSSO`'s `$flowToken` | Leave `Default RelayState` blank at the IdP, confirm IdP posts to `/plugins/samlsso/front/acs/{id}` matching that row's ID, and set your IdP portal start URL to `/?samlIdpId={id}`. See [Solicited Flow](Unsollicited-‐-IdP-initiated-login-flows). |
| **"SAML Response replay protection"** / assertion ID already used | User double-clicked submit or pressed browser Refresh/Back on `/front/acs/{id}` | Start a fresh login from `https://glpi.example.com/`. Never bookmark `/plugins/samlsso/front/acs/{id}`. |
| **"Your SAML authentication request timed out"** (`/index.php?noAuto=1`) | User took longer than **Request Timeout** (default 15 min) at the IdP prompt, or server clock is skewed | Sign in again; if immediate logins time out or fail `NotBefore`/`NotOnOrAfter`, check NTP and the **Timezone Diagnostic Popover** on the **Security** tab. |
| **Entra ID error `AADSTS75011`** (*Authentication method X doesn't match requested AuthnContext*) | GLPI requested `PasswordProtectedTransport`, but the user signed in via Windows Hello, FIDO2, or passwordless MFA | On `samlSSO`'s **Identity provider** tab, set **Requested AuthnContext** to **`none`** and save. |
| **Duplicate attribute error** (`Found an Attribute element with duplicated Name`) | IdP (most commonly Keycloak) emitted two `<saml:Attribute>` blocks with the same `Name` | Deduplicate client scope mappers in Keycloak (enable *Single Group Attribute* on group mappers). See [Keycloak Guide](Configure-Keycloak). |
| **User authenticates at IdP, then GLPI denies login (`User not found` or account collision)** | Either **User JIT** is `Off` for a new user, OR the incoming `NameId`/email collides with a **local `DB_GLPI` user** (such as `glpi`) | Enable **User JIT** for new external users, and never test SAML using an email/username owned by a local `DB_GLPI` admin account (`samlSSO` blocks local account takeover by design). |
| **User logs in via SAML but sees *"You don't have right to connect"* / empty permissions** | Active **JIT Import Rules** matched without assigning an `Entity` + `Profile`, or a rule fired *"To be unaware of import"* | Open **Administration > Rules > JIT import rules**, ensure matching rules assign **both** an `Entity` (e.g., `Root entity`) and a `Profile`, and test via the **Test** button. |
| **UI looks broken or routes `404` right after a manual plugin upgrade** | Stale GLPI Twig/Symfony routing cache owned by a different OS user | Run `sudo -u www-data php bin/console cache:clear` in GLPI root. |

---

## Generating a Fresh SP Certificate & Private Key via CLI (OpenSSL)

If you prefer generating your Service Provider keypair from a terminal instead of using the **Generate Keypair** button in the **Service provider** tab:

### Linux / macOS / WSL
```bash
openssl req -new -newkey rsa:4096 -sha256 -days 3650 -nodes -x509 \
  -keyout sp_private.key \
  -out sp_certificate.crt
```
* `-newkey rsa:4096` `-sha256`: Generates a 4096-bit RSA key signed with SHA-256.
* `-days 3650`: Valid for 10 years.
* `-nodes`: Leaves the private key unencrypted on disk (no interactive passphrase prompt) so PHP/OpenSSL can load it at runtime (`samlSSO` encrypts it automatically via `GLPIKey` when saved to the database, or keep `sp_private.key` `chmod 600` outside `GLPI_ROOT` when using `SP Private Key Source = file`).

*(Note when pasting PEM files edited on Windows: ensure standard PEM `-----BEGIN...-----` headers are intact and avoid corrupting line breaks; `samlSSO` validates PEM structure on save.)*

---

## Emergency Recovery When Locked Out by `Enforce SSO`

1. **If you configured `SAMLSSO_BYPASS_TOKEN` / `PLUGIN_SAMLSSO_BYPASS_TOKEN`:**
   Visit `https://glpi.example.com/?bypass=1&token=<YOUR_SECRET_TOKEN>` to unlock local login for your session. *(See [Login Scenarios & Bypass](Login-Scenarios-and-Bypass).)*
2. **If no bypass token was configured and you have database access:**
   Disable SSO enforcement directly in MySQL/MariaDB:
   ```sql
   UPDATE glpi_plugin_samlsso_configs SET enforce_sso = 0;
   ```
   You can then sign in immediately at `https://glpi.example.com/` with your local GLPI `super-admin` account.
