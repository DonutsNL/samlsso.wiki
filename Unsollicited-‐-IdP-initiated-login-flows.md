# Solicited State Machine & IdP-Initiated (Dashboard) Logins

`samlSSO` is built around a strict **9-phase security state machine** (`LoginState`). Every login accepted into GLPI must come from a **Service Provider-Initiated (Solicited)** SAML handshake.

Does that mean your users cannot click a GLPI tile inside Microsoft MyApps, Okta, Keycloak, or Google Workspace? **No — dashboard tiles work seamlessly**, and you have two supported ways to run them without sacrificing security.

---

## 1. Why Raw Unsolicited Assertions Are Never Accepted Directly

When a user clicks an app tile on an IdP portal without a custom start URL, the IdP generates an **unsolicited** `SAMLResponse` (one with no `InResponseTo` request ID) and posts it straight to GLPI's ACS endpoint.

Directly logging a user in from an unsolicited assertion creates serious protocol weaknesses:
* **No Request Binding (`InResponseTo`):** GLPI has no proof that *this* browser session initiated the login attempt.
* **Login CSRF / Session Swapping:** An attacker can trick a victim's browser into posting an attacker-controlled SAML assertion, silently logging the victim into the attacker's account.
* **Weakened Replay Boundaries:** Without a one-time server-side `AuthnRequest` state waiting in `PHASE_SAML_ACS`, replay protection relies solely on post-hoc assertion ID caching.

For these reasons, `samlSSO` **never** grants a GLPI session directly from an unsolicited SAML response, and you should **never** modify PHP code to bypass `PHASE_SAML_ACS` validation.

---

## 2. How `samlSSO` Handles Dashboard Clicks Automatically (Double-Pass Solicited Flow)

In `samlSSO` v1.3.x, if an Identity Provider sends an unsolicited `SAMLResponse` to `/plugins/samlsso/front/acs/{idpId}` when no `PHASE_SAML_ACS` state exists, `samlSSO` automatically converts it into a **solicited** login:

```mermaid
sequenceDiagram
    autonumber
    actor Browser as User Browser
    participant IDP as IdP Portal (MyApps / Okta)
    participant GLPI as GLPI samlSSO (/front/acs/{id})

    Browser->>IDP: Clicks GLPI App Tile
    IDP-->>Browser: Posts Unsolicited SAMLResponse
    Browser->>GLPI: POST /plugins/samlsso/front/acs/{id} (No solicited state)
    Note over GLPI: Discards unverified assertion, creates Phase 2 LoginState and AuthnRequest
    GLPI-->>Browser: HTTP 302 Redirect to IdP SSO URL (Solicited Pass)
    Browser->>IDP: Sends AuthnRequest (User already signed in at IdP)
    IDP-->>Browser: Posts Solicited SAMLResponse (with matching InResponseTo)
    Browser->>GLPI: POST /plugins/samlsso/front/acs/{id}
    Note over GLPI: Validates Phase 2, InResponseTo, and signature, then mints stateful GLPI session
    GLPI-->>Browser: HTTP 200 meta-refresh into GLPI (resets cross-site chain)
```

Because the user just clicked the tile inside their authenticated IdP dashboard, they already hold an active SSO session at the IdP — so the second pass happens silently in the background with zero extra password prompts!

> [!NOTE]
> Automatic re-initiation skips `ForceAuthn` on that bounce so the IdP does not prompt the user to type their password a second time right after clicking the dashboard tile.

---

## 3. Recommended Optimization: Configure the Initiation ("Magic") Link

While the automatic Double-Pass flow works out of the box, configuring your IdP portal tile (or intranet bookmark) to use `samlSSO`'s **Initiation Link** saves the extra browser round-trip by starting the state machine at GLPI on the very first click:

```text
https://your-glpi.example.com/?samlIdpId=X
```

*(Replace `X` with the numeric **ID** of your IdP configuration shown in **Setup > Plugins > samlSSO**, e.g., `?samlIdpId=1`.)*

<img width="782" height="415" alt="Finding your IdP ID in samlSSO" src="https://github.com/user-attachments/assets/ff8f0b16-1d8d-499c-a893-ab69ec9d3d69" />

### Where to Configure the Initiation Link in Major IdPs

Keep your **ACS / Reply URL** pointing to `https://your-glpi.example.com/plugins/samlsso/front/acs/X`, and paste `https://your-glpi.example.com/?samlIdpId=X` into the portal start-URL field:

| Identity Provider | Field to Set to `https://your-glpi.example.com/?samlIdpId=X` | Vendor Documentation |
| :--- | :--- | :--- |
| **Microsoft Entra ID (Azure AD)** | **Sign on URL** *(Basic SAML Configuration)* | [Entra SAML Protocol Docs](https://learn.microsoft.com/en-us/entra/identity-platform/single-sign-on-saml-protocol) |
| **Keycloak** | **Home URL** *(Client Settings)* | [Keycloak Client Settings](https://www.keycloak.org/docs/latest/server_admin/#_client_settings) |
| **Okta** | **Initiate login URL** *(App Integration Settings)* | [Okta SAML App Wizard](https://help.okta.com/en-us/content/topics/apps/apps_app_integration_wizard_saml.htm) |
| **Google Workspace** | **Start URL** *(Service Provider Details)* | [Google SAML App Setup](https://support.google.com/a/answer/6087519) |

---

## 4. Still Seeing *"GLPI did not expect an assertion from this IdP"*?

If an error screen still reports an unexpected assertion even after the solicited redirect pass, check these four environmental causes:

1. **Browser Back/Refresh Button or Bookmarked ACS URL (Most Common):** Because `/front/acs/{id}` correlates handshakes one-time in `glpi_plugin_samlsso_loginstates` (`InResponseTo` + `RelayState`), refreshing `/front/acs/X` or pressing Back re-submits an already consumed `Phase 4` / `Phase 9` state. Users must bookmark `https://your-glpi.example.com/` (or `/?samlIdpId=X`), **never** `/plugins/samlsso/front/acs/X` or the IdP's login form URL.
2. **Static `Default RelayState` Configured at the IdP:** `samlSSO` uses SAML `RelayState` exclusively for its per-request anti-CSRF `$flowToken`. Leave **Default RelayState** blank in your IdP (Okta, Ping, ADFS, OneLogin) so the IdP echoes `samlSSO`'s `RelayState` unchanged instead of overwriting it.
3. **Wrong `{idpId}` in the IdP's Reply/ACS URL:** Confirm that IdP profile `#1` posts to `/plugins/samlsso/front/acs/1` and not `/acs/2`.
4. **Expired `Request Timeout` or Clock Drift:** If the user waited longer than **Request Timeout** (default 15 minutes) at the IdP login prompt before submitting credentials, the `Phase 2` state transitions to `Phase 7 (Timed Out)`.
