# Technical Overview: samlsso State-Machine & Assertion Logic

This document describes the internal architecture of the **samlsso** plugin, focusing on how it manages authentication states and handles security during the SAML assertion process.

## 1. Core Architecture: The State-Machine
The plugin is built as a strict state-machine to ensure session integrity. By tracking the "Phase" of a login in the database, the plugin prevents unauthorized or unsolicited assertions from being processed.

### src/LoginState.php
This file manages the `samlsso_loginstates` table, which tracks the lifecycle of an authentication attempt.
* **Phases of Authentication**:
    * **PHASE_INITIAL (1)**: Initial visit to GLPI.
    * **PHASE_SAML_ACS (2)**: Redirected to IdP; GLPI is now waiting for a response at the ACS endpoint.
    * **PHASE_SAML_AUTH (3)**: Received SAML response; currently validating the assertion.
    * **PHASE_GLPI_AUTH (4)**: SAML is valid; now synchronizing or logging into the GLPI user core.
* **Security Features**:
    * **Replay Protection**: Stores `SAML_RESPONSE_ID` to ensure an assertion cannot be reused.
    * **Unsolicited Detection**: Flags requests that did not originate from a GLPI-initiated redirect.

---

## 2. Assertion Logic (src/LoginFlow/)
The `src/LoginFlow` subfolder contains the specialized logic for handling the SAML protocol and user integration.

### src/LoginFlow/Acs.php (Assertion Consumer Service)
The "gatekeeper" of the plugin. It processes the incoming `SAMLResponse` POST data.
* **Validation Steps**:
    1. **Phase Check**: Rejects any request if the session is not in `PHASE_SAML_ACS`. This prevents IdP-initiated logins from proceeding without a "Magic Link".
    2. **Unique Response ID**: Validates that the SAML Response ID has not been processed previously to block replay attacks.
    3. **Cryptographic Validation**: Uses the OneLogin library to verify signatures and XML integrity.
* **Common Errors**:
    * **"GLPI did not expect an assertion"**: Triggered when a response arrives but no "Phase 2" state exists in the database.

### src/LoginFlow/Auth.php
Bridges the validated SAML data into the GLPI native authentication system.
* **User Loading**: Uses the claims from the IdP to find or Just-In-Time (JIT) create a GLPI user object.
* **Authorization**: Sets `auth_succeded` to finalize the session within the GLPI core.

### src/LoginFlow/User.php
Handles the mapping of SAML attributes to GLPI user fields and manages JIT user provisioning.

---

## 3. Routing & Controllers (src/Controller/)
The `src/Controller` subfolder manages the web endpoints used by the IdP and administrators.

### src/Controller/SamlSsoController.php
Registers the modern Symfony routes required for GLPI 10/11.
* **ACS Route (`front/acs/{idpId}`)**: The target URL for IdP assertions. It uses `STRATEGY_NO_CHECK` to allow anonymous POST requests from the IdP.
* **Metadata Route (`front/meta/{idpId}`)**: Provides the SP Metadata XML for IdP configuration.
* **Config Routes**: Manages the administrative interface for the plugin.

---

## 4. Configuration Logic (src/Config/)
The `src/Config` subfolder manages how the plugin stores and retrieves IdP settings.

* **ConfigEntity.php**: Encapsulates a single IdP configuration, including certificates and endpoint URLs.
* **ConfigForm.php**: Manages the rendering and submission of the plugin's setup pages.

---

## 5. Troubleshooting Assertion Errors

| Error Message | Source File | Cause & Resolution |
| :--- | :--- | :--- |
| **"GLPI did not expect an assertion..."** | `Acs.php` | The login was started from an IdP dashboard (Unsolicited). **Fix**: Use the Magic Link (`?samlIdpId=X`). |
| **"samlResponse has already been used"** | `Acs.php` | A replay attack or accidental browser refresh was detected. |
| **"Failed to fetch state using sessionId"** | `LoginState.php` | The PHP session was lost or rotated before the IdP responded. |
| **"Could not process samlResponse"** | `Acs.php` | The SAML XML is malformed or the IdP configuration (certificates) is incorrect. |

---
*Documentation compiled from samlsso source v1.2.5.*