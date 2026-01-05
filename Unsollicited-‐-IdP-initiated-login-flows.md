# Support for IdP-Initiated SSO (Dashboard Logins)

## 1. Why GLPI shows a "Security Error"
The **samlsso** plugin is designed as a **State-Machine**. For security reasons, it strictly enforces **Service Provider (SP) Initiated** authentication. This ensures that every login response GLPI receives is one that GLPI actually requested.

### The standard (expected) flow:
1. You visit GLPI and click the "Login" button.
2. GLPI creates a secure session "state" (**Phase 1**) and redirects you to your IdP.
3. The IdP authenticates you and sends you back with a token (**Phase 2**).
4. GLPI checks the session, sees it was expecting this specific response, and logs you in.

### The Dashboard (broken) flow:
1. You click a tile in your IdP Dashboard (Okta, Azure/Entra, Keycloak).
2. The IdP sends you directly to GLPI with an "unsolicited" token.
3. GLPI looks for a "Phase 1" state in your session. Since the process didn't start at GLPI, no state exists.
4. GLPI triggers the error: **"GLPI did not expect an assertion from this Idp."**

---

## 2. The Recommended Solution: use the "Magic Link"
The "Magic Link" is the safest way to support dashboards. It essentially "bounces" the user through a specific GLPI URL to start the state machine properly before the IdP tries to log them in.

### The Magic Link Format
`https://your-glpi-url.com/?samlIdpId=X`  
*(Replace **X** with your IdP ID. You can find this ID in the GLPI Setup > SAML SSO configuration).*
<img width="782" height="415" alt="image" src="https://github.com/user-attachments/assets/ff8f0b16-1d8d-499c-a893-ab69ec9d3d69" />


### How to configure your IdP
You must configure your IdP to use this Magic Link as the **starting point**. Note that your **ACS/Reply URL** must remain unchanged (pointing to `.../acs.php`).

| Identity Provider | Field to Configure | Documentation Reference |
| :--- | :--- | :--- |
| **Microsoft Entra (Azure)** | **Sign on URL** | [Azure SAML Docs](https://learn.microsoft.com/en-us/entra/identity-platform/single-sign-on-saml-protocol) |
| **Keycloak** | **Home URL** | [Keycloak Client Settings](https://www.keycloak.org/docs/latest/server_admin/#_client_settings) |
| **Okta** | **Initiate login URL** | [Okta App Integration](https://help.okta.com/en-us/content/topics/apps/apps_app_integration_wizard_saml.htm) |
| **Google Workspace** | **Start URL** | [Google SAML Setup](https://support.google.com/a/answer/6087519) |

---

## 3. The Advanced Workaround: Manual Code Change
If your IdP is strictly limited and does not support custom initiation URLs, you can manually disable the state-machine check.

> [!CAUTION]
> **Security Implications:** Disabling this check allows the plugin to accept "unsolicited" SAML assertions. This increases your exposure to **Replay Attacks** (where a captured token is reused) and **CSRF** and **Regression Errors** because we dont test this specific codepath. Use this only if GLPI is hosted in a secured, internal network.

### Implementation
1. Open the file: `src/LoginFlow/Acs.php`.
2. Locate the validation block that checks the `LoginState`.
3. Comment out the block as shown below:

```php
// Only if the registered session is in phase PHASE_SAML_ACS (2) do we allow further
// processing. This check is to prevent parallel requests or intentionally created
// race-conditions.
/* if($this->state->getPhase() != LoginState::PHASE_SAML_ACS){
    $this->printError(__("GLPI did not expect an assertion from this Idp...", PLUGIN_NAME), ...);
}
*/