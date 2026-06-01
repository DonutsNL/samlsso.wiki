# Technical Overview: samlsso State-Machine, Assertion Logic, & JIT Provisioning

This document describes the internal architecture of the **samlsso** plugin, focusing on how it manages authentication states, processes SAML assertions, and automates user creation via Just-In-Time (JIT) logic.

## 1. Core Architecture: The State-Machine
The plugin uses a strict state-machine to ensure session integrity. By tracking the "Phase" of a login in the database, the plugin prevents unauthorized or unsolicited assertions.

### src/LoginState.php
This class manages the `samlsso_loginstates` table, tracking the lifecycle of an authentication attempt.
* **Phases of Authentication**:
    * **PHASE_INITIAL (1)**: The user has arrived at GLPI but has not started the SAML process yet.
    * **PHASE_SAML_ACS (2)**: GLPI has redirected the user to the IdP; the system is now waiting for a response at the ACS endpoint.
    * **PHASE_SAML_AUTH (3)**: A SAML response has been received and is currently being validated.
    * **PHASE_GLPI_AUTH (4)**: SAML validation passed; the user is now being authenticated within the GLPI user core.
* **Security Features**:
    * **Replay Protection**: Stores the `SAML_RESPONSE_ID` to ensure an assertion cannot be reused.
    * **Unsolicited Detection**: Flagging requests that arrive without a matching `SAML_REQUEST_ID` in the database.

---

## 2. Assertion & JIT Logic (src/LoginFlow/)
The `src/LoginFlow` subfolder contains the specialized logic for protocol handling and user integration.

### src/LoginFlow/Acs.php (Assertion Consumer Service)
The primary entry point for incoming `SAMLResponse` data.
* **Validation Steps**:
    1. **Phase Check**: Rejects requests if the session is not in `PHASE_SAML_ACS`. This prevents standard IdP-initiated logins from proceeding without a "Magic Link".
    2. **Unique Response ID**: Validates that the SAML Response ID has not been processed previously to block replay attacks.
    3. **Cryptographic Validation**: Uses the OneLogin library to verify signatures and XML integrity.

### src/LoginFlow/User.php (JIT Provisioning)
This file handles the logic for finding existing users or creating new ones based on IdP claims.
* **User Identification**: The plugin searches for existing GLPI users based on the attribute mapped to the username (typically the NameID or a specific claim).
* **Just-In-Time (JIT) Creation**: If a user is not found and JIT is enabled in the configuration, this class automatically creates the user record in GLPI.
* **Attribute Mapping**: It maps IdP claims (e.g., email, real name, phone number) to native GLPI user fields during the creation or update process.

### src/LoginFlow/Auth.php
Bridges the validated SAML data into the GLPI native authentication system.
* **User Loading**: Calls `User->getOrCreateUser()` to finalize the user object.
* **Authorization**: Sets the `auth_succeded` property to officially grant the user access to GLPI.

---

## 3. Routing & Controllers (src/Controller/)
Manages web endpoints used by IdPs and administrators.

### src/Controller/SamlSsoController.php
Registers the modern Symfony routes required for GLPI 10/11.
* **ACS Route (`front/acs/{idpId}`)**: The target for IdP assertions. It uses `STRATEGY_NO_CHECK` to allow anonymous POST requests from the IdP.
* **Metadata Route (`front/meta/{idpId}`)**: Provides the SP Metadata XML for IdP configuration.

---

## 4. Configuration Logic (src/Config/)
Manages how the plugin stores and retrieves IdP settings.

* **ConfigEntity.php**: Encapsulates a single IdP configuration, including certificates, attribute mappings for JIT, and endpoint URLs.
* **ConfigForm.php**: Manages the rendering and submission of the plugin's administrative setup pages.

---

## 5. Troubleshooting Assertion & JIT Errors

| Error Message | Source File | Cause & Resolution |
| :--- | :--- | :--- |
| **"GLPI did not expect an assertion..."** | `Acs.php` | The login was started from an IdP dashboard. **Fix**: Use the Magic Link (`?samlIdpId=X`). |
| **"samlResponse has already been used"** | `Acs.php` | A replay attack or accidental browser refresh was detected. |
| **"User not found"** | `User.php` | SAML succeeded, but JIT is disabled and no matching user exists in GLPI. |
| **"Failed to update state in database"** | `LoginState.php` | A database error or session timeout occurred while transitioning phases. |


## Security Hardening
- **Open Redirect Protection**: The `redirect` parameter is now strictly validated to allow only relative paths.
    - *Explanation*: Redirects to external domains (e.g., `http://evil.com`) are blocked. Only paths starting with `/` or internal GLPI page names are permitted. This prevents attackers from using the plugin as an open relay for phishing.
- **Log Data Privacy**: Implemented conditional redaction for sensitive SAML data.
    - *Behavior*: Sensitive SAML requests and responses are now redacted in `php-errors.log` and `samlsso-errors.log` by default.
    - *Troubleshooting*: To view the full SAML payload for debugging, administrators must enable the **Debug** option in the specific IDP configuration.

## Developer Guide
- **LoginState State Machine**: The state machine now includes `getSafeRedirect()` and `getSafeStateForLogging($debug)` methods. These should be used in all login flows to ensure security and privacy compliance.

---
*Documentation compiled from samlsso source v1.2.5.*

##LoginFlow##
<img width="749" height="916" alt="image" src="https://github.com/user-attachments/assets/8116ca6a-4d30-41cc-86c9-93c981db1368" />
<img width="779" height="1043" alt="image" src="https://github.com/user-attachments/assets/947d044e-525e-4f85-8e29-75b5823a6d0b" />
<img width="520" height="479" alt="image" src="https://github.com/user-attachments/assets/3eb4e174-d864-4225-bb07-669f0bf62bbd" />

#ACS Flow##
<img width="607" height="1036" alt="image" src="https://github.com/user-attachments/assets/248d8314-2a8c-4901-89e3-eea5a9214eae" />
<img width="730" height="610" alt="image" src="https://github.com/user-attachments/assets/9a5a5547-313e-4364-b84c-4fd874af303a" />
<img width="486" height="693" alt="image" src="https://github.com/user-attachments/assets/15e134ae-3291-47c4-bb4f-4ef2a55f088d" />


##Claims mapping##
<img width="1324" height="857" alt="image" src="https://github.com/user-attachments/assets/e7b52c26-e9f2-4a78-b966-eb4c750590ce" />

