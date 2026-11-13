# GLPI samlSSO Administrator's Manual (v1.3.x Index)

> [!NOTE]
> The monolithic v1.3.0 manual has been reorganized into focused, up-to-date wiki guides covering **v1.3.2+** so you can find exact answers faster. All sections from the original manual are linked below.

---

## Complete Manual Chapters

1. **[Wiki Home & 5-Minute Quick-Start](Home)**
2. **[Installation, Prerequisites & Lifecycle Operations](Installation-and-Lifecycle)**
   * GLPI Marketplace, GLPI Network Cloud (Teclib hosted), manual ZIP installs/upgrades, Twig cache clearing, `SanityChecker`, and CLI tools.
3. **[Running samlSSO in Docker, Containers & Behind Reverse Proxies](Enable-samlSSO-inside-Docker-containers)**
   * Official `glpi/glpi` `.ini` mounts, session cookies, `memory_limit = 512M`, Apache SSL vs. TLS-offloading proxies, Symfony `TrustedProxies`, `Requests Proxied`, and secret mounting.
4. **[SAML 2.0 Basics](Basics-‐-SAML2)** & **[Solicited Flow / IdP-Initiated Dashboard Logins](Unsollicited-‐-IdP-initiated-login-flows)**
5. **[Login Scenarios, UI Modes & Break-Glass Bypass](Login-Scenarios-and-Bypass)**
   * Coexistence buttons, `Userdomain` email routing, Enforced Single-IdP SSO, `?noAuto=1`, and cryptographic `?bypass=1&token=...`.
6. **[Tab-by-Tab Configuration Reference](Tab-by-Tab-Configuration-Reference)** & **[Under the Hood: `onelogin/php-saml`, `Strict` Mode & Certificate Dependencies](PhpSaml-Configuration-and-Dependencies)**
   * Every field across **General**, **Transit**, **Service provider**, **Identity provider**, **Security**, **Claim Mapping**, and **Logging**, exact `php-saml` `$settings` mappings, `Strict` & certificate dependencies, JSON Backup/Restore, and SP Keypair Generation.
7. **[Timeouts, Clock Synchronization & Secret Management](Timeouts-Clocks-and-Secrets)**
8. **[Claim Mapping, Presets, User Sync & JIT Import Rules](Claim-Mapping-and-JIT-Rules)**
9. **[Exclusions, Single Logout, Force Logoff & Automatic Actions](Exclusions-Logout-and-Cron)**
10. **Identity Provider Integration Guides (9 Major IdPs):**
    * **[Microsoft Entra ID (Azure AD), Okta, Google Workspace & ADFS](Configure-Entra-ID-and-Okta)**
    * **[Keycloak](Configure-Keycloak)**
    * **[Ping Identity, Authentik, OneLogin & JumpCloud](Configure-Ping-Authentik-OneLogin-and-JumpCloud)**
    * **[WatchGuard AuthPoint](Configure-Watchguard-AuthPoint)**
11. **[Troubleshooting Playbook](Troubleshooting-Playbook)** & **[Updating Vendor Libraries Manually](Manually-update-OneLogin-and-related-libraries)**
12. **[Architecture, 9-Phase State Machine & Database Reference](2-‐-Architectural-documentation)** & **[Fail2Ban Hardening](IDEA:-Hardening-using-samlsso-state-table)**

---

## Support the Project

`samlSSO` is developed and maintained as an open-source project by **Chris Gralike**. If this plugin makes your work easier, consider supporting ongoing maintenance:

* **[Buy Me a Coffee](https://www.buymeacoffee.com/DonutsNL)**
* **[Join the Discord Community](https://discord.gg/KyMdkqJcGz)**
