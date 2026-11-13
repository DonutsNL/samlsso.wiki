# Exclusions, Single Logout, Force Logoff & Automatic Actions

Beyond interactive browser logins, day-to-day GLPI administration involves automated agents, REST API integrations, clean sign-out workflows, emergency session termination, and database maintenance. This page covers all four.

---

## 1. Excluded Paths & User-Agents (`samlSSO Exclusions`)

When **Enforce SSO** is enabled, `samlSSO` intercepts unauthenticated HTTP requests in GLPI's `post_init` hook and redirects them to your Identity Provider. While human browsers handle `302` redirects to an IdP login screen naturally, **machine-to-machine clients** (inventory agents, REST API scripts, cron webhooks, monitoring probes) will break if redirected to an HTML SSO login page!

*(Note: Background GLPI AJAX calls and `/front/acs/` + `/front/logout/` SAML endpoints are already bypassed automatically in code.)*

### Managing Exclusion Rules
Open **Setup > Dropdowns > samlSSO exclusions** (or click **Excluded paths** in the top menu of **Setup > Plugins > samlSSO**).

Each exclusion rule can match on **URI Path**, **HTTP User-Agent**, or **both**:
* **Exclude Path (`ExcludePath`):** Matches request paths (e.g., `/apirest.php`, `/api.php`, `/front/cron.php`, `/marketplace/glpiinventory/`, `/plugins/fusioninventory/`).
* **Client Agent (`ClientAgent`):** Matches `User-Agent` substrings sent by automated clients (e.g., `GLPI-Agent`, `FusionInventory-Agent`, `curl`).

> [!TIP]
> **Silent Fast-Exit by Design:** When `Exclude::isExcluded()` matches a request, `samlSSO` exits immediately *before* creating a `glpi_plugin_samlsso_loginstates` row. This prevents high-frequency inventory agents and API calls from flooding your SAML state table with thousands of dummy rows per hour.

---

## 2. Single Logout (SLO) vs. Local Logout

Signing out of an SSO-connected application has a classic UX trap: if **Enforce SSO** is enabled and a user clicks "Logout" in GLPI, destroying only their local GLPI session redirects them to `/`, which immediately bounces them back to the IdP (where they are still signed in) and logs them right back into GLPI!

`samlSSO` handles this cleanly in two stages:

### Case A: `Single Logout Service URL` (`idp_single_logout_service`) Is Configured
When a SAML-authenticated user clicks **Logout** in GLPI, `samlSSO` intercepts the logout before destroying the session and presents a clear choice page (**"🤔 How would you like to proceed?"**):

1. **If `Enforce SSO` is `Off`:**
   * **Log out everywhere (`?sloLogout=1`):** Clears the local GLPI session (`Phase 8: Logged Out`) and dispatches a SAML `LogoutRequest` (carrying the user's `NameID` and `NameIDFormat`, optionally signed with your SP Private Key) to your IdP's **Single Logout Service URL**, signing the user out across connected SSO apps.
   * **Continue with local logout (`?localLogout=1&noAUTO=1`):** Signs out of GLPI only while keeping the user's IdP session alive.
2. **If `Enforce SSO` is `On`:**
   * Explains that a local-only logout would immediately re-authenticate them, and offers **Log out everywhere** (full IdP SLO), **Go back to GLPI**, or closing the browser tab.

### Case B: IdP Callback to `SloUrl` (`/plugins/samlsso/front/logout/{idpId}`)
When your IdP finishes processing the `LogoutRequest` and redirects the user back to GLPI's **SloUrl** (`/plugins/samlsso/front/logout/{idpId}`), `samlSSO` renders a dedicated **"Logged Out"** confirmation screen (`loggedOut.html.twig`) whose **"Sign in again"** button links to `/index.php?noAuto=1` — preventing immediate auto-relogin loops!

---

## 3. Administrative Force Logoff & Account Disable

If an employee leaves mid-shift or you spot suspicious activity in the **Logging** tab (for example, an unexpected country flag or IP address):

1. Go to **Setup > Plugins > samlSSO**, open the IdP configuration, and switch to the **Logging** tab.
2. Locate the user's active session row (`Phase 4: GLPI Authed`).
3. Click **Force Logoff & Disable** and confirm the prompt.

What happens immediately:
* The user's `glpi_users.is_active` flag is set to **`0` (Disabled)** in GLPI Core so they cannot re-authenticate via SAML or local credentials.
* Their `LoginState` row transitions to **`Phase 6: Forced Logoff`**.
* On their **very next click or background AJAX request**, `LoginFlow::doAuth()` intercepts the session, destroys it via `Session::cleanOnLogout()` (returning `HTTP 401` to AJAX calls or redirecting page loads to `/index.php?noAuto=1` with *"You have been forcefully logged out by an administrator"*), and transitions the row to `Phase 8: Logged Out`.

---

## 4. Automatic Actions (GLPI Cron Tasks)

During installation, `samlSSO` registers two background tasks under **Setup > Automatic actions** (configured in **`CLI` / External** mode by default so they run via GLPI's standard system cron `php front/cron.php`):

### A. `cleanSessionSAML` — Purge Old SAML Login States
* **Default Frequency:** Daily (`86400s`)
* **Default Parameter (`param`):** `30` (retention period in days)
* **What it does:** Deletes rows from `glpi_plugin_samlsso_loginstates` whose `lastClickTime` is older than the configured retention cutoff (calculated from PHP's runtime clock), keeping the **Logging** tab fast and preventing unbounded database growth, and logs the purged row count to `files/_log/samlssoevents.log`.
* **Special parameter values:**
  * `0`: Infinite retention (disables purging if you export rows externally to a SIEM).
  * `> 0` and `< 1` (e.g., fractional input): Defaults to an **8-hour working day** retention cutoff.
  * `>= 1`: Retains `N` full 24-hour days.

### B. `updateGeoIP` — Refresh Offline Country Lookup Database
* **Default Frequency:** Every 30 days
* **Privacy-First Design:** `samlSSO` **never** sends your users' IP addresses to external GeoIP web APIs during login. Instead, `LoginState` resolves country codes locally against an offline binary/CSV database stored inside the plugin, which `updateGeoIP` refreshes periodically over HTTPS (enforcing TLS peer verification and atomic file replacement).
* **Manual CLI Trigger:** You can also refresh the GeoIP database anytime from the command line:
  ```bash
  php /var/www/glpi/plugins/samlsso/tools/update_geoip.php
  ```
