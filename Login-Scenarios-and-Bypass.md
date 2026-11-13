# Login Scenarios, UI Modes & Emergency Break-Glass Bypass

`samlSSO` adapts GLPI's login screen and authentication routing automatically based on how you configure your Identity Provider(s). You do not edit Twig templates to switch modes — the behavior follows directly from **Is active**, **Userdomain**, and **Enforce SSO**.

---

## 1. The Four Login Experience Modes

### Mode 1: Coexistence (Local Login + SAML Buttons)
* **How to enable:** Activate one or more IdPs (`Is active = On`), leave **Userdomain** empty, and keep **Enforce SSO** disabled (`Off`).
* **What users see:** GLPI's standard username/password form appears above a **"Login with external provider"** section (customizable via **Login Header Text**) displaying a button for each active IdP.
* **Button branding:** Each IdP button displays its **Friendly Name** (automatically truncated to 12 characters on buttons to keep the layout clean) plus either a searchable **FontAwesome icon** (`conf_icon`, e.g. `fa-brands fa-microsoft`) or a custom **Icon Image URL** (`conf_icon_url`).
* **Best for:** Phased rollouts, mixed environments where external contractors use local/LDAP accounts while staff use SSO, or multi-IdP setups.

### Mode 2: Email-Domain Auto-Routing (`Userdomain` / Hidden Password Field)
* **How to enable:** Enter an email domain (for example, `company.com`) in the **Userdomain** (`conf_domain`) field on the **General** tab, and keep **Enforce SSO** `Off`.
* **What changes automatically on the login screen:**
  1. The **SAML button for that IdP is hidden** so unauthenticated visitors cannot enumerate which external Identity Providers your organization uses.
  2. The **Password**, **Authentication source**, and **Remember me** fields are hidden via CSS, leaving only the single **Login** input field and submit button. *(Any other active IdPs without a `Userdomain` still show their buttons.)*
* **How routing works:** When a user types `john.doe@company.com` and submits, `samlSSO` extracts `company.com`, matches it to the configured IdP, and immediately redirects the browser into a solicited SAML handshake with that IdP.
* **Best for:** Multi-tenant or multi-subsidiary GLPI instances (`subsidiary-a.com` -> Entra Tenant A, `subsidiary-b.com` -> Okta Tenant B) where you want a clean identifier-first login experience.

### Mode 3: Enforced Single-IdP SSO (Zero-Click Auto-Redirect)
* **How to enable:** Have **exactly one** active IdP configured, open its **Security** tab, and enable **Enforce SSO** (`enforce_sso = On`).
* **What happens:**
  1. Unauthenticated visitors opening GLPI are **immediately redirected** to your IdP without stopping at the GLPI login screen.
  2. Even if someone crafts a raw `HTTP POST` with `login_name` and `login_password` directly to GLPI's backend, `setup.php` intercepts and nullifies the credentials (logging `"SSO enforcement blocked local login attempt"` to `files/_log/samlssoevents.log`).
* **Single-IdP Safety Rule:** If you configure **more than one** IdP in `samlSSO`, **Enforce SSO** cannot know which IdP to force-redirect users to — so `samlSSO` automatically disables `enforce_sso` and displays a warning tooltip explaining why.

### Mode 4: Direct Portal / Bookmark Trigger (`?samlIdpId=X`)
* **How to use:** Link directly to `https://glpi.example.com/?samlIdpId=1` (where `1` is the numeric row ID of an active IdP).
* **What happens:** Regardless of whether buttons are hidden or multiple IdPs exist, `samlSSO` immediately starts a solicited SAML login against IdP `1` (preserving any GLPI `redirect` parameter so deep links to tickets still open the right ticket after login!).

---

## 2. Stopping Auto-Redirect (`?noAuto=1`) vs. Emergency Break-Glass Bypass

Administrators often ask: *"If I enable **Enforce SSO** or hide the password field with **Userdomain**, how do I log in as a local `super-admin` when my IdP has an outage or certificate expiry?"*

`samlSSO` separates **pausing automatic redirect** from **unlocking local password login**:

| URL Parameter | Token Required? | What It Does |
| :--- | :--- | :--- |
| `/?noAuto=1` *(or `/?noAUTO=1`)* | **No** | **Pauses automatic IdP redirect only.** Used after Single Logout or SAML `Request Timeout` so the browser rests on the login page instead of auto-redirecting in a loop. Does **not** unlock local password login when `Enforce SSO` is active. |
| `/?bypass=1&token=<SECRET>` | **Yes** *(Cryptographic secret)* | **Full Break-Glass Administrator Bypass.** Disables auto-redirect, restores hidden local Username/Password/Auth-Source fields on the login screen, and authorizes local `DB_GLPI` authentication for your current PHP session. |

> [!IMPORTANT]
> **Why `?bypass=1` alone does nothing:** Allowing an unauthenticated query parameter (`?bypass=1`) without a secret token would let any attacker bypass **Enforce SSO** and brute-force local GLPI accounts. Break-glass bypass is **disabled by default (fail-closed)** until you configure a server-side secret token.

---

## 3. Setting Up Break-Glass Emergency Access (Recommended Before Enabling `Enforce SSO`)

Before turning on **Enforce SSO** or **Userdomain**, configure a high-entropy secret token (e.g., 32+ random characters from `openssl rand -hex 24`) using **either** an environment variable or a PHP constant:

### Option A: Environment Variable (Docker / Kubernetes / systemd)
Set `SAMLSSO_BYPASS_TOKEN` in your container or PHP-FPM environment:
```yaml
environment:
  - SAMLSSO_BYPASS_TOKEN=9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
```

### Option B: PHP Constant (`config/local_define.php` or `config/config_db.php`)
Define `PLUGIN_SAMLSSO_BYPASS_TOKEN` in `<GLPI_CONFIG_DIR>/local_define.php` (or at the bottom of `config_db.php`):
```php
define('PLUGIN_SAMLSSO_BYPASS_TOKEN', '9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08');
```
*(If both are defined, `PLUGIN_SAMLSSO_BYPASS_TOKEN` takes precedence over `SAMLSSO_BYPASS_TOKEN`.)*

### Using the Break-Glass Link During an IdP Outage
1. Open your browser to:
   ```text
   https://glpi.example.com/?bypass=1&token=9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
   ```
   *(The alias `&bypass_token=...` is also accepted.)*
2. `samlSSO` compares your token in constant time (`hash_equals`), marks your session as authorized for bypass, and displays the full local GLPI login form.
3. Sign in with your local GLPI administrator account (recorded in `files/_log/samlssoevents.log` as `"SSO bypass authorized local login attempt"`).
4. **Automatic Cleanup:** Immediately after your local login succeeds, `setup.php` strips `bypass` and `bypass_token` from `$_SESSION` so the bypass state does not linger beyond that single login.

> [!TIP]
> **Locked out right now without a token configured?** If you enabled `Enforce SSO` before configuring `SAMLSSO_BYPASS_TOKEN` and your IdP is down, run this SQL query on your GLPI database to restore local login immediately:
> ```sql
> UPDATE glpi_plugin_samlsso_configs SET enforce_sso = 0;
> ```
