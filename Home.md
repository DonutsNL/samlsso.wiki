# GLPI samlSSO Administrator & Architecture Wiki

Welcome to the official documentation for **samlSSO** (v1.3.2+) — a SAML 2.0 Single Sign-On plugin for **GLPI 11 and GLPI 12**, written and maintained by **Chris Gralike** ([DonutsNL](https://github.com/DonutsNL)) as a ground-up rewrite inspired by Derrick Smith's original PhpSaml plugin.

This wiki is written for **GLPI administrators, DevOps engineers, and security teams**. It explains how to install and configure `samlSSO`, why its security state machine behaves the way it does, how to run it reliably inside Docker containers and behind reverse proxies, and how to use its less obvious power features.

---

## Compatibility at a Glance

| Requirement | Supported Versions / Notes |
| :--- | :--- |
| **GLPI** | `11.0.0` – `12.9.99` (dual compatibility layer for GLPI 11 & GLPI 12) |
| **PHP** | `8.0+` (`8.2+` recommended), with `simplexml` and `openssl` extensions |
| **PHP Memory** | `memory_limit >= 512M` recommended for parsing large SAML assertions |
| **Session Cookies** | `session.cookie_httponly = On`, `session.cookie_samesite = Strict` (or `Lax`), `session.cookie_secure = On` (over HTTPS) |
| **Core SAML Engine** | `onelogin/php-saml` & `robrichards/xmlseclibs` |

---

## 5-Minute Quick-Start Roadmap

If you are setting up your first Identity Provider, follow these five steps in order:

1. **[Verify Prerequisites & Install](Installation-and-Lifecycle)** — Confirm your PHP session cookie settings and `memory_limit >= 512M`, then install and activate `samlSSO`. *(Running in Docker or behind Nginx/Traefik? Read **[Docker, Containers & Reverse Proxies](Enable-samlSSO-inside-Docker-containers)** first.)*
2. **Create an IdP Profile in GLPI** — Go to **Setup > Plugins > samlSSO** (or **Setup > samlSSO**), click **+ Add**, name your provider, and open its **Service provider** tab. Generate a fresh SP certificate & private key pair (replace the default `withlove.from.donuts.nl` example certificate) and copy your **Entity ID** (`https://glpi.example.com/` — keep the trailing `/`) and **AcsUrl** (`/plugins/samlsso/front/acs/{id}`).
3. **Register GLPI in Your Identity Provider** — Create a SAML 2.0 application in [Microsoft Entra ID / Okta / Google / ADFS](Configure-Entra-ID-and-Okta), [Keycloak](Configure-Keycloak), [Ping / Authentik / OneLogin / JumpCloud](Configure-Ping-Authentik-OneLogin-and-JumpCloud), or [WatchGuard AuthPoint](Configure-Watchguard-AuthPoint) using the SP Entity ID and `AcsUrl`.
4. **Paste IdP Metadata Details into GLPI** — Copy the IdP's **Entity ID**, **Single Sign-On URL**, optional **Single Logout URL**, and **X.509 Certificate** into the **Identity provider** tab, toggle **Is active** on the **General** tab, and click **Save**.
5. **Test & Map Claims** — Log in once from a private/incognito browser window so `samlSSO` passively records the incoming SAML attribute names, then fine-tune user fields and profile rules in **[Claim Mapping, Presets & JIT Rules](Claim-Mapping-and-JIT-Rules)**.

---

## Documentation Map

### 1. Getting Started & Deployment Environments
* **[Installation, Upgrades & Lifecycle](Installation-and-Lifecycle)** — Marketplace, GLPI Network Cloud, manual upgrades, Twig cache notes, `SanityChecker`, and CLI maintenance scripts.
* **[SAML 2.0 Basics](Basics-‐-SAML2)** — A plain-language primer on SP vs. IdP, assertions, bindings (`HTTP-POST` vs `HTTP-Redirect`), certificates, and NameIDs.
* **[Docker, Containers & Reverse Proxies](Enable-samlSSO-inside-Docker-containers)** — Essential setup & caveats for `glpi/glpi` containers, TLS-offloading reverse proxies (Nginx, NPM, Traefik, Caddy, Kubernetes), Symfony `TrustedProxies`, `Requests Proxied`, and external secret mounting.

### 2. Configuration & Hidden Power Features
* **[Login Scenarios & Emergency Bypass](Login-Scenarios-and-Bypass)** — Button coexistence, email-domain auto-routing (`Userdomain` hiding local password fields), Enforced Single-IdP SSO, `?noAuto=1`, and break-glass `?bypass=1&token=...`.
* **[Tab-by-Tab Configuration Reference](Tab-by-Tab-Configuration-Reference)** — Every setting across all 7 tabs (`General`, `Transit`, `Service provider`, `Identity provider`, `Security`, `Claim Mapping`, `Logging`), hover diagnostic popovers, `MetaUrl` debug gating, SP keypair generator, and JSON Backup/Restore.
* **[Under the Hood: `onelogin/php-saml`, `Strict` Mode & Certificates](PhpSaml-Configuration-and-Dependencies)** — Plain-language guide to how `php-saml` uses every toggle, what `Strict` mode controls (and auto-disables), which certificate is required for each feature, and subtle SAML gotchas.
* **[Claim Mapping, Presets & JIT Rules](Claim-Mapping-and-JIT-Rules)** — User matching order, local-account collision protection, passive claim discovery, anonymized XML viewer, YAML presets, `Sync on Login`, and multi-value group rules.
* **[Per-IdP SCIM 2.0 Provisioning (Beta)](Configure-SCIM-Provisioning)** — Automated HTTPS-only user & group onboarding, immediate session/token offboarding, SHA-256 Bearer tokens, `scim_group_policy` modes, and Entra ID / Okta setup.
* **[Migrating Existing Users from LDAP to SAML](Migrating-Users-from-LDAP-to-SAML)** — Non-destructive, reversible in-place `Auth::LDAP` -> `Auth::EXTERNAL` migration via `tools/migrate_ldap_users.php` with `GLPIKey` HMAC-signed user-ID registers.
* **[Exclusions, Logout & Cron Tasks](Exclusions-Logout-and-Cron)** — Protecting API/agent/cron traffic, Single Logout (SLO), administrative **Force Logoff & Disable**, `cleanSessionSAML`, and offline GeoIP updates.

### 3. Design Principles & Security
* **[Solicited Flow & IdP-Initiated Logins](Unsollicited-‐-IdP-initiated-login-flows)** — Why raw unsolicited assertions are rejected, how Double-Pass Solicited Re-Authentication handles IdP portal tiles automatically, and how `?samlIdpId=X` bookmark links work.
* **[Timeouts, Clocks & Secret Storage](Timeouts-Clocks-and-Secrets)** — Why `Request Timeout` differs from GLPI's session inactivity timeout, single PHP clock authority, timezone diagnostics, and storing SP private keys via `GLPIKey`, `file`, `env`, or `define`.
* **[Hardening with Fail2Ban & State Logs](IDEA:-Hardening-using-samlsso-state-table)** — Detecting anomalous authentication traffic from `glpi_plugin_samlsso_loginstates`.

### 4. Identity Provider Setup Guides (9 Major IdPs)
* **[Microsoft Entra ID, Okta, Google Workspace & ADFS](Configure-Entra-ID-and-Okta)** *(includes quick comparison matrix for all 9 IdPs + Standard & Encrypted Entra profiles)*
* **[Keycloak](Configure-Keycloak)** *(includes fixing duplicate SAML attribute mappers)*
* **[Ping Identity, Authentik, OneLogin & JumpCloud](Configure-Ping-Authentik-OneLogin-and-JumpCloud)**
* **[WatchGuard AuthPoint](Configure-Watchguard-AuthPoint)**

### 5. Troubleshooting & Architecture
* **[Troubleshooting Playbook](Troubleshooting-Playbook)** — Fast symptom-to-fix lookup for common SAML, proxy, certificate, rule, and lockout issues.
* **[Troubleshooting: "Session Expired" Behind a Proxy](Troubleshooting-"Session-Expired"-error-with-Docker-Proxy)**
* **[Troubleshooting: Container Crashes During Login](Container-crashes-during-SAML-Login)**
* **[Updating OneLogin & XML Libraries Manually](Manually-update-OneLogin-and-related-libraries)**
* **[Architecture & Database Reference](2-‐-Architectural-documentation)** — The 9-phase `LoginState` state machine, Domain ADRs (`0001`–`0008`), class layout, and database schema.

---

## Community, Credits & Support

`samlSSO` is maintained in off-hours as open-source software (AGPLv3) and officially listed on the GLPI Marketplace.

* **Community & Questions:** [Join the Discord server](https://discord.gg/KyMdkqJcGz) or open an issue on [GitHub](https://github.com/DonutsNL/samlsso/issues).
* **Translations:** Help localize the plugin on [Transifex](https://app.transifex.com/quinquies/samlsso/).
* **Support the Project:** If `samlSSO` saves your team time in production, consider supporting ongoing maintenance via **[Buy Me a Coffee](https://www.buymeacoffee.com/DonutsNL)** or starring the [GitHub repository](https://github.com/DonutsNL/samlsso).

Special thanks to community contributors including `@beeone42`, `@froberts0n`, `@andreaPress`, `@eduardomozart`, `@dollierp`, `@MikeDevresse`, `@Neozlag`, `@tomas321`, `@albertogalisteo`, `@KawanCostaNs`, `@enricomv`, `@Siruv`, `@SpyK-01`, and everyone who has contributed translations, bug reports, and coffees.
