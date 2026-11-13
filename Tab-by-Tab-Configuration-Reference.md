# Tab-by-Tab Configuration Reference

Navigate to **Setup > Plugins > samlSSO** (or **Setup > samlSSO**) to view your Identity Provider table. From this main overview you can:
* Click **+ Add** in the top bar to create a new Identity Provider configuration (IDs `1..999`).
* Use the quick navigation links to jump directly to **Excluded paths** or **JIT import rules**.
* Click **Backup / Restore** in the top-right corner to export all non-deleted IdP profiles and their Claim Mapping rows to a single JSON file, or perform a clean pre-validated restore. *(Note: raw `sp_private_key` values are intentionally excluded from JSON exports for security; if your restore file has any validation error, `samlSSO` aborts before touching your existing database rows.)*

---

## Built-In UI Diagnostics: Hover Popovers & Tab Indicators

`samlSSO` keeps forms clean by surfacing warnings, validation errors, and live server diagnostics through **interactive badges and hover/click popovers**:
* **Tab Warning Triangles (`⚠️`):** If a certificate is expired, a private key modulus does not match, `strict` mode is off, or a mapped claim has not been observed yet, the affected tab header displays a warning indicator so you never miss a misconfiguration buried on another tab.
* **Label Warning/Info Icons:** Next to any field with a warning, error, or diagnostic check (such as **Requests Proxied** or **Request Timeout**), hover over or click the icon to inspect the full message or HTML diagnostic table. Hovering inside the popover keeps it open so you can read or copy values easily.

---

## Tab 1: General

Controls profile activation, debugging, login button appearance, and email-domain routing.

| Field | Database Column | What It Does & Caveats |
| :--- | :--- | :--- |
| **Name** | `name` | Friendly label shown on the IdP table and login button (button labels over 12 characters are cleanly shortened on the login form). |
| **Is active** | `is_active` | Master toggle enabling or disabling this IdP. Disabled IdPs hide their login button and reject all authentication/ACS requests (`fail-closed`). |
| **Debug** | `debug` | **Important dual behavior:**<br>1. Unredacts detailed SAML error messages on error screens and writes full diagnostic traces to `files/_log/samlsso-errors.log` (when `Off`, PII and SAML payloads are redacted and end users see a generic safe message).<br>2. **Exposes `MetaUrl` (`/plugins/samlsso/front/meta/{id}`)** and shows a footer reminder: `⚠️ Warning SP metadata exposed!`. Keep `Debug` **Off** in steady-state production unless your IdP polls `MetaUrl`. |
| **Login Icon** | `conf_icon` | Interactive visual picker searching GLPI's bundled FontAwesome Solid, Regular, and Brand icons (e.g., `fa-brands fa-microsoft`, `fa-brands fa-google`). |
| **Custom Icon URL** | `conf_icon_url` | Optional image URL (or relative path) used instead of the FontAwesome icon on this IdP's login button. |
| **Login Header Text** | `login_header_text` | Custom heading displayed above the SSO buttons on GLPI's login page (defaults to *"Login with external provider"*). |
| **Userdomain** | `conf_domain` | Optional email suffix (e.g., `company.com`). When set, **hides this IdP's button** and **hides GLPI's local password/auth-source fields**, routing users automatically when they enter `user@company.com`. *(See [Login Scenarios & Bypass](Login-Scenarios-and-Bypass).)* |
| **Comments** | `comment` | Free-text admin notes (change ticket numbers, IdP owner contacts, certificate renewal reminders). |

---

## Tab 2: Transit

Controls HTTP/XML transport compression, reverse-proxy URL reconstruction, XML schema checks, and URL encoding quirks. *(For exact `onelogin/php-saml` `$settings` mappings, see [Under the Hood: `onelogin/php-saml`, `Strict` & Certificates](PhpSaml-Configuration-and-Dependencies).)*

| Field | Database Column | What It Does & Caveats |
| :--- | :--- | :--- |
| **Compress Requests** | `compress_requests` | Deflate-compresses (`gzdeflate`) outbound `AuthnRequest` and `LogoutRequest` payloads. Most IdPs expect compression on `HTTP-Redirect` requests (leave `On` unless your IdP explicitly rejects deflated requests). |
| **Compress Responses** | `compress_responses` | Deflate-compresses outbound `HTTP-Redirect` `<LogoutResponse>` payloads in `php-saml` (inbound `HTTP-POST` `SAMLResponse` messages are Base64-only per the SAML 2.0 spec). Safe to leave `On`. |
| **Requests Proxied** | `proxied` | **Must be `On` whenever GLPI sits behind an SSL-offloading reverse proxy, ingress, or load balancer** (`https://` external -> `http://` internal). Instructs `php-saml` to honor `X-Forwarded-Proto`/`Host`/`Port` during URL/Destination checks and allows `LoginState` to record validated client IPs from `X-Forwarded-For`. Hover the field icon to inspect the live **Proxy Environment Diagnostic Table**. |
| **Lowercase URL Encoding** | `lowercase_url_encoding` | Uses RFC 3986 `rawurlencode()` instead of form `urlencode()` when signing outbound `HTTP-Redirect` queries. **Required for Microsoft ADFS** compatibility on Redirect-binding signatures. |
| **Validate XML** | `validate_xml` | Validates inbound SAML XML payloads against official SAML 2.0 XSD schemas. **Note:** `php-saml` only executes XML schema validation when **Strict** mode (on the **Security** tab) is also enabled. |
| **Relax Destination Validation** | `validate_destination` | Allows incoming `SAMLResponse` / `LogoutRequest` envelopes to have an **empty** `Destination=""` attribute (needed by a few legacy IdPs). Does **not** bypass a wrong `http://` vs `https://` URL — use **Requests Proxied** for reverse proxies. |

---

## Tab 3: Service provider

Displays GLPI's unique read-only endpoints (with one-click clipboard buttons) and manages GLPI's SP cryptographic identity.

### Endpoints & Metadata (Read-Only — Derived from GLPI's `URL of the application`)
* **Entity ID:** Your GLPI base URL **with a trailing slash** (e.g., `https://glpi.example.com/`). Always use the clipboard copy button and paste that exact string (including the trailing `/`) into your IdP's *Audience URI / Identifier (Entity ID)* field.
* **MetaUrl:** `https://glpi.example.com/plugins/samlsso/front/meta/{id}` — Serves SP XML metadata **only while `Debug` is enabled** on the **General** tab. When `Debug` is `Off`, visiting `MetaUrl` returns `<xml><error>Invalid id or metadata not exposed.</error></xml>` to prevent unauthenticated attackers from enumerating your configured IdPs and certificates. *(Tip: `php-saml` only includes `<KeyDescriptor use="encryption">` in `MetaUrl` when **Require Encrypted Assertions** is enabled on the **Security** tab.)*
* **AcsUrl:** `https://glpi.example.com/plugins/samlsso/front/acs/{id}` — Your Assertion Consumer Service URL (`HTTP-POST` binding). Every IdP row has its own numeric `{id}`.
* **SloUrl:** `https://glpi.example.com/plugins/samlsso/front/logout/{id}` — Your Single Logout return endpoint.

### Name ID Policy & Certificates
* **NameID Format (`sp_nameid_format`):** Instructs the IdP which subject format to send in `<saml:NameID>`:
  * `emailAddress` *(Recommended)* — Cleanest human-readable match against GLPI usernames and emails.
  * `unspecified` — Accepts whatever default `NameID` your IdP is configured to emit.
  * `persistent` — Stable pseudonymous UUID per user (requires **User JIT** and mapped `email`/`realname`/`firstname` claims so GLPI users remain recognizable).
  * `transient` — Random one-time ID on every login (**avoid in GLPI**; with JIT enabled it creates a brand-new orphan GLPI user on every login!).
* **Generate Keypair Button:** Opens a modal to generate a fresh self-signed X.509 certificate and matching private key (RSA `2048`/`3072`/`4096` or ECDSA `P-256`/`P-384`/`P-521` with `SHA-256`/`384`/`512`) and populates the fields directly. **Always replace the default `withlove.from.donuts.nl` example certificate.**
* **SP Certificate (`sp_certificate`):** Public PEM X.509 certificate (`-----BEGIN CERTIFICATE-----`). Validated automatically via OpenSSL for expiry and key modulus parity. Upload this public certificate to your IdP if you enable outbound request signing or inbound assertion encryption.
* **SP Private Key Source (`sp_private_key_source`) & SP Private Key (`sp_private_key`):** Choose **`Database`** (encrypted at rest via `GLPIKey`; leave blank when saving later edits to keep your existing stored key), **`File on Server`** (path outside `GLPI_ROOT`), **`Environment Variable`**, or **`PHP Constant`**. *(See [Timeouts, Clocks & Secrets](Timeouts-Clocks-and-Secrets).)*

---

## Tab 4: Identity provider

Holds the connection endpoints, authentication context policy, and public signing certificate of your external IdP.

| Field | Database Column | What It Does & Caveats |
| :--- | :--- | :--- |
| **IdP Entity ID** | `idp_entity_id` | Exact `entityID` URI from your IdP's SAML metadata XML (e.g., `https://sts.windows.net/<tenant-id>/`). |
| **Single Sign-On Service URL** | `idp_single_sign_on_service` | IdP's `HTTP-Redirect` SSO endpoint URL. |
| **Single Logout Service URL** | `idp_single_logout_service` | Optional IdP SLO endpoint URL. When populated, clicking Logout in GLPI presents the Single Logout choice screen. |
| **Requested AuthnContext** | `requested_authn_context` | Multi-select checkboxes specifying acceptable authentication methods at the IdP (or **`none`**, which omits `<RequestedAuthnContext>` completely — **recommended for Entra ID / Okta federated or passwordless/Windows Hello flows** where forcing `PasswordProtectedTransport` causes IdP errors!). |
| **AuthnContext Comparison** | `requested_authn_context_comparison` | How strictly the IdP evaluates `RequestedAuthnContext` (`exact`, `minimum`, `better`, `maximum`). |
| **IdP X.509 Certificate** | `idp_certificate` | The IdP's public signing certificate in PEM format (`-----BEGIN CERTIFICATE-----` ... `-----END CERTIFICATE-----`, Unix `\n` line endings). Displays green `🆗 Valid Certificate found: <CN>` and validity dates when parsed cleanly. |

---

## Tab 5: Security

Configures SSO enforcement, handshake timeouts, `php-saml` `Strict` protocol validation, JIT provisioning toggles, and inbound/outbound cryptographic signing & encryption flags.

> [!NOTE]
> **Automatic Dependency Guards (`validateAdvancedConfig`):**
> * **If your SP Certificate or SP Private Key is missing or modulus-mismatched**, `samlSSO` automatically resets **Encrypt NameID**, **Sign AuthnRequests**, **Sign Logout Requests**, and **Sign Logout Responses** to `Off` on save with a warning.
> * **If `Strict` mode is set to `Off`**, `samlSSO` automatically resets **Want Messages Signed**, **Want Assertions Signed**, **Want Assertions Encrypted**, and **Want NameID** to `Off` on save because `onelogin/php-saml` only enforces those checks while `Strict = On`. Remember to turn **`Want Assertions Signed`** and **`Want NameID`** back `On` after re-enabling `Strict`!
> * For the complete **`Strict` Mode & Certificate Dependency Matrix**, read **[Under the Hood: `onelogin/php-saml`, `Strict` Mode & Certificate Dependencies](PhpSaml-Configuration-and-Dependencies)**.

### Enforcement, Timeouts & Provisioning
* **Enforce SSO (`enforce_sso`):** Auto-redirects unauthenticated visitors straight to this IdP and blocks local password logins. Automatically disabled if more than one IdP exists.
* **Request Timeout (`request_timeout`):** Minutes (`15` default) allowed between sending `AuthnRequest` and receiving `SAMLResponse` before expiring to `/index.php?noAuto=1`. Includes the **Timezone Diagnostic Popover**.
* **Inactivity Timeout (`inactivity_timeout`):** Read-only display of GLPI Core's active `session.gc_maxlifetime` (in minutes).
* **Strict Mode (`strict`):** Instructs `onelogin/php-saml` to enforce full SAML 2.0 protocol validation (`Destination`, `Audience`, `Issuer`, `InResponseTo`, `NotBefore`/`NotOnOrAfter`, XML signature wrapping checks). `samlSSO` respects your configuration if you temporarily turn `Strict` off while debugging a tricky proxy/IdP setup, but surfaces a prominent red `⚠️` risk warning until `Strict` is re-enabled.
* **User JIT (`user_jit`):** Automatically creates a new external GLPI user (`Auth::EXTERNAL` bound to this IdP ID) on first successful SAML login when no matching external user exists.
* **Sync on Login (`sync_on_login`):** Re-applies mapped user attributes (name, email, phone, registration number, title, location fields) and re-evaluates **JIT Import Rules** on **every** login instead of only at user creation. *(Includes a hover reminder that IdP claim mistakes will immediately sync into GLPI user profiles.)*

### Inbound Security (What GLPI Demands from the IdP)
* **Want Messages Signed (`security_wantmessagessigned`):** Rejects `<samlp:Response>` envelopes whose outer message is not signed by the IdP.
* **Want Assertions Signed (`security_wantassertionssigned`):** Rejects `<saml:Assertion>` elements that are not individually signed by the IdP. *(Enable at least one — and ideally **Want Assertions Signed** — in every production setup!)*
* **Want Assertions Encrypted (`security_wantassertionsencrypted`):** Requires incoming `<saml:EncryptedAssertion>` encrypted with GLPI's SP Certificate.
* **Want NameID (`security_wantnameid`):** Requires a `<saml:NameID>` subject element in every assertion (recommended `On`).

### Outbound Security (What GLPI Signs / Encrypts Toward the IdP)
* **Encrypt NameID (`security_nameidencrypted`):** Encrypts outbound NameID elements using the IdP certificate.
* **Force Authn (`force_authn`):** Sets `ForceAuthn="true"` on outbound `AuthnRequest` messages, asking the IdP to re-authenticate the user interactively even if they already have an active browser SSO session.
* **Sign AuthnRequests (`security_authnrequestssigned`):** Signs outbound `AuthnRequest` redirects with GLPI's SP Private Key.
* **Sign Logout Requests / Responses (`security_logoutrequestsigned` / `security_logoutresponsesigned`):** Signs outbound SLO requests and responses.
* **Sign SP Metadata (`security_signmetadata`):** Digitally signs the XML output served at `MetaUrl` when `Debug` is enabled.

---

## Tab 6: Claim Mapping

Maps SAML assertion attributes to GLPI user profile fields and `RuleSaml` criteria, with built-in YAML presets, passive claim auto-discovery, and a PII-sanitized SAML XML structure viewer.
* Covered in full detail in **[Claim Mapping, Presets & JIT Rules](Claim-Mapping-and-JIT-Rules)**.

---

## Tab 7: SCIM (`Beta`, v1.4.0+)

Exposes a per-IdP stateless HTTPS-only RFC 7643 / 7644 SCIM 2.0 endpoint (`/plugins/samlsso/front/scim/v2/{id}`) with SHA-256 Bearer token generation (`db`, `env`, or `define`), IPv4/IPv6 CIDR allowlisting, `scim_group_policy` (`Create & Manage Groups`, `Link Existing GLPI Groups Only`, or `Disabled`), immediate user offboarding (`disable` or `trashbin`), and live sync counters.
* Covered in full detail in **[Per-IdP SCIM 2.0 Provisioning (Beta)](Configure-SCIM-Provisioning)**.

---

## Tab 8: Logging

Provides a searchable, paginated audit table of `glpi_plugin_samlsso_loginstates` showing every authentication attempt, active session, and failure across all 9 state-machine phases:

* **Search & Filter:** Search by username, PHP session ID, redirect location, or row ID.
* **Offline GeoIP Country Flags:** Displays the country flag and IP tooltip next to each login attempt (resolved locally via the offline GeoIP database without sending user IPs to third-party APIs at login time!).
* **Phase Badges & Interactive Hints:** Hovering over stuck **`Phase 2: SAML ACS Expected`** badges opens a contextual troubleshooting popover listing the top causes (mismatched `AcsUrl`, missing `Requests Proxied`, or abandoned browser tab).
* **Location & Login Flow Trace Popovers:** Click the map-pin icon to view the captured post-login redirect URL, or click the terminal icon (`Login Flow Trace`) to inspect the step-by-step trace recorded during that handshake (`OnlyOneIdpEnforced`, `finalIdp`, `Fatal Error`, rule matches, etc.).
* **Force Logoff & Disable:** Click **Force Logoff & Disable** on any active user row to immediately mark their `LoginState` as `Phase 6 (Forced Logoff)` and set `is_active = 0` on their GLPI user record — kicking them out on their very next page click or AJAX request!
