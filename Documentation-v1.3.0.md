# GLPI samlSSO Plugin: Complete Administrator's Manual

This manual provides an in-depth reference for GLPI Administrators. It covers installation, tab-by-tab configuration, architecture, integration guides for major Identity Providers (IDPs), and advanced administration routines.

---

## Table of Contents
1. [Installation & Lifecycle Operations](#1-installation--lifecycle-operations)
2. [Managing IDPs: The IDP Table & Backups](#2-managing-idps-the-idp-table--backups)
3. [Tab-by-Tab Configuration Field Guide](#3-tab-by-tab-configuration-field-guide)
4. [SAML Login Scenarios & UI Designs](#4-saml-login-scenarios--ui-designs)
5. [User Mapping, JIT Provisioning, and Rules Engine](#5-user-mapping-jit-provisioning-and-rules-engine)
6. [Exclusions and SSO Bypass](#6-exclusions-and-sso-bypass)
7. [Logging, Debugging, and Session Termination](#7-logging-debugging-and-session-termination)
8. [Major IDP Integration Guides](#8-major-idp-integration-guides)
9. [Support & Buy Me a Coffee](#9-support--buy-me-a-coffee)
10. [Technical Instructions & Developer Architecture](#10-technical-instructions--developer-architecture)

---

## 1. Installation & Lifecycle Operations

### Installation Options
* **Via GLPI Marketplace:**
  If your GLPI environment is hosted or uses the marketplace, search for **samlSSO** and click **Install**.
  * **Note for Hosted Environments (e.g., GLPI Network Cloud):** Cloud-hosted environments run on a pseudo-managed marketplace that limits installing unapproved or raw community plugins. If `samlSSO` is not visible or disabled, **contact the GLPI Cloud support team** to request its addition or whitelist it for your environment.
* **Manual Installation:**
  Download the latest release zip from GitHub, extract it, and place it in your GLPI directory under `plugins/samlsso/`. Make sure files are owned by your web server user (e.g. `www-data` or `apache`).

### Upgrading php-saml & Vendor Libraries manually
The plugin depends on the secure `onelogin/php-saml` and `robrichards/xmlseclibs` libraries. If a critical security patch is released for these libraries before a new plugin release is published, you can update them manually:
1. Access the plugin root directory: `/var/www/glpi/plugins/samlsso`.
2. Run Composer directly to update dependencies:
   ```bash
   composer update onelogin/php-saml robrichards/xmlseclibs --no-dev
   ```
3. If Composer is not installed on the webserver, download the updated vendor folder on a local machine running PHP and upload the vendor folder content over the existing `plugins/samlsso/vendor/` folder.

---

## 2. Managing IDPs: The IDP Table & Backups

Go to **Setup > Plugins > samlSSO** to open the main configuration panel.

### Adding an IDP
Click the **"+" (Add)** button in the top menu to create a new provider configuration. Each provider requires a unique name and matching endpoint URLs from your IDP metadata.

### Configuration Backups (Important Security Warning)
The plugin allows you to export/backup individual or all configurations.
> [!CAUTION]
> **Backup Security:** The exported configuration files contain highly sensitive parameters, including your **private cryptographic keys (`sp_private_key`)** and API secrets.
> * Store backups inside encrypted, access-restricted vaults.
> * Never leave backup files on shared drives or public workspaces.
> * Securely delete/purge local copies once configurations are restored.

---

## 3. Tab-by-Tab Configuration Field Guide

When editing an IDP, the settings are organized into four main tabs:

### Tab A: General Configuration
* **Name (`name`):** Friendly label shown on the login button if buttons are visible.
* **Active (`is_active`):** Enables or disables this IDP.
* **Email Domain (`conf_domain`):** Used to route users automatically when they type their email address into the GLPI login field.
* **Entity ID (`idp_entity_id`):** The unique identifier of the Identity Provider (from IDP metadata).
* **Single Sign-On Service URL (`idp_single_sign_on_service`):** The URL where GLPI sends SAML AuthnRequests (HTTP-Redirect).
* **Single Logout Service URL (`idp_single_logout_service`):** The URL where GLPI redirects users to sign out from the IDP.
* **IDP Certificate (`idp_certificate`):** The public X.509 certificate used by the IDP to sign SAML assertions.

### Tab B: Cryptography & Security Settings
* **SP Certificate (`sp_certificate`):** The public X.509 certificate generated for your GLPI instance (Service Provider).
* **SP Private Key (`sp_private_key`):** The corresponding private key used by GLPI to sign assertions.
* **Sign AuthnRequests (`security_authnrequestssigned`):** Digitally signs AuthnRequests sent to the IDP.
* **Sign Logout Requests (`security_logoutrequestsigned`):** Digitally signs SLO requests sent to the IDP.
* **Sign Logout Responses (`security_logoutresponsesigned`):** Digitally signs SLO responses.
* **Want Assertions Encrypted (`security_wantassertionsencrypted`):** Requires the IDP to encrypt assertions.
* **Validate XML Signature (`validate_xml`):** Strictly validates the XML signature structure of incoming responses.
* **Request Timeout (`request_timeout`):** Sets the maximum time (in minutes, default 15) that a SAML login request state can remain pending before it times out.

### Tab C: Claim Mapping
This tab maps incoming SAML Assertion attributes to GLPI user fields.
* **Field Selectors:** Map claims like User ID, First Name, Last Name, Email, Phone, and Job Title.
* **Presets:** Quick-fill templates for **Microsoft Entra ID, Okta, and Keycloak** schemas.

### Tab D: Exclusions & Rules
Configure bypass paths and matching rules that dictate how users are authorized upon logging in.

---

## 4. SAML Login Scenarios & UI Designs

### Scenario 1: Default Login (Coexistence)
Traditional login fields coexist alongside SAML buttons. Users can enter local database passwords or click a SAML button.
* **Use case:** Transition periods, or instances where external contractors use SAML but internal admins use local database credentials.

### Scenario 2: Hidden Local Logins
Traditional login fields are hidden, displaying only SAML button options.
* **Use case:** Eliminating credentials on local servers while retaining choice between multiple external SAML providers.

### Scenario 3: Enforced SSO (Auto-Redirect)
Unauthenticated users visiting GLPI are immediately redirected to the IDP.
* **Use case:** Full enterprise lock-in with a single IDP.

---

## 5. User Mapping, JIT Provisioning, and Rules Engine

### Just-in-Time (JIT) Provisioning
When a user logs in via SAML, GLPI checks if their username (usually mapped from `NameID` or `samlAccountName`) exists.
* If **User JIT** is enabled, a new user profile is created automatically inside GLPI using the mapped attributes.

### Rules Engine
The plugin uses a rules engine to automatically assign entities, groups, and profiles based on SAML group/role claims:
* **Caveat on Multi-Value Claims:** SAML group claims are often passed as arrays. Ensure your rule criteria match the correct formats (e.g., using `regex` or `contains` operators instead of exact string equality).

---

## 6. Exclusions and SSO Bypass

### Exclude Rules
Exclude specific networks, pages, or user-agents from SSO redirection rules:
* **GLPI Agents:** Exclude User-Agents like `GLPI-Agent` or `FusionInventory` to prevent automated inventory scripts from hitting redirect loops.
* **CLI/API Hooks:** Ensure API paths (e.g., `/api/`) are excluded to preserve REST/Webservices integrations.

---

## 7. Logging, Debugging, and Session Termination

### Tracing Logs
Inside each IDP under the **Logs** tab, administrators can examine serialized steps, showing exactly which claims were received, which rules were executed, and the outcome.

### Force Logoff (Session Termination)
If you suspect a user session is compromised or want to force a logout:
1. Open the **Logging & Active Sessions** tab.
2. Click **Force Logoff** next to the user's active login state.
3. On their next page load, they will be signed out of GLPI immediately and redirected to the login interface.

---

## 8. Major IDP Integration Guides

### Guide 1: Keycloak
1. Create a new client. Select protocol **SAML**.
2. **Client ID:** Your GLPI Entity ID.
3. **Master SAML Processing URL:** `https://your-glpi.local/plugins/samlsso/front/acs.php`.
4. Delete the default **role list** client scope if assertion parsing issues arise.

### Guide 2: Microsoft Entra ID (Azure AD)
1. Go to **Enterprise Applications > New Application > Create your own application**.
2. Select **SAML** as the Single Sign-On method.
3. Set **Identifier (Entity ID)** and **Reply URL (ACS URL)** to your GLPI ACS endpoint.
4. Download the **Certificate (Base64)** and upload it as your IDP certificate in GLPI.

### Guide 3: Okta
1. Create a new App Integration. Select **SAML 2.0**.
2. Set **Single Sign On URL** to your GLPI ACS endpoint.
3. Set **Audience URI (SP Entity ID)** to your GLPI Entity ID.
4. Copy the Metadata URL or certificates into GLPI.

---

## 9. Support & Buy Me a Coffee

This plugin is developed and maintained as an open-source project by Chris Gralike. If this plugin makes your work easier, please consider supporting the project!

☕ **[Buy Me a Coffee to support the project!](https://www.buymeacoffee.com/DonutsNL)**

---

## 10. Technical Instructions & Developer Architecture

### A. Runtime Execution Flowcharts

#### 1. The SAML Login Redirection Flow (Init)
```mermaid
sequenceDiagram
    autonumber
    actor User as User Browser
    participant GLPI as GLPI Web Server
    participant DB as LoginState Database
    participant IDP as Identity Provider (e.g. Keycloak)

    User->>GLPI: Requests GLPI Index Page (unauthenticated)
    GLPI->>GLPI: Triggers post_init hook (LoginFlow::doAuth)
    GLPI->>DB: Loads or writes initial LoginState (phase: PHASE_INITIAL 1)
    GLPI->>GLPI: Checks SSO Enforcement status
    GLPI->>DB: Updates phase to PHASE_SAML_ACS (2) & saves SAML Request ID
    GLPI-->>User: Sends HTTP 302 Redirect to IDP SingleSignOn URL
    User->>IDP: Navigates to IDP Login
```

#### 2. The Assertion Consumer Service (ACS) Flow
```mermaid
sequenceDiagram
    autonumber
    actor User as User Browser
    participant ACS as plugins/samlsso/front/acs.php
    participant DB as LoginState Database
    participant GLPI as GLPI Core Session

    User->>ACS: Submits HTTP POST with SAMLResponse & InResponseTo
    ACS->>DB: Retrieves LoginState matching InResponseTo (SAML Request ID)
    alt State not found or phase !== PHASE_SAML_ACS
        ACS-->>User: Returns HTTP 403 / 400 (Access Denied / Stale State)
    else State valid
        ACS->>ACS: Decrypts & validates SAML assertion signatures
        ACS->>DB: Updates phase to PHASE_SAML_AUTH (3)
        ACS->>ACS: Triggers User lookup / JIT User creation
        ACS->>GLPI: Initiates GLPI User Session (Session::init)
        ACS->>DB: Updates phase to PHASE_GLPI_AUTH (4) & records Session ID
        ACS-->>User: Sends HTTP 200 Meta Refresh Redirect to GLPI homepage
    end
```

#### 3. Just-in-Time (JIT) User Creation Flow
```mermaid
flowchart TD
    A[SAML Claim Extraction] --> B{Does User exist in GLPI?}
    B -- Yes --> C[Update mapped attributes & Sync on Login]
    B -- No --> D{Is JIT User creation active?}
    D -- No --> E[Fail Authentication with Access Denied]
    D -- Yes --> F[Trigger GLPI Rules Engine with SAML Claims input]
    F --> G[Assign default Profiles / Entities / Groups]
    G --> H[Write User to glpi_users database]
    H --> I[Complete Session Authentication]
```

---

### B. Plugin Directory Structure

```text
plugins/samlsso/
├── config/                  # Configuration files
├── docs/                    # Architectural decision records (ADR)
├── src/
│   ├── ClaimMap.php         # Parses assertion claims
│   ├── Config.php           # Config DB interface wrappers
│   ├── Exclude.php          # Route & User-Agent bypass validation
│   ├── GlpiAuth.php         # Interface wrapper to GLPI Core Auth system
│   ├── LoginFlow.php        # Coordinator of doAuth redirection checks
│   ├── LoginState.php       # DB model tracking current session ID & authentication phase
│   ├── RuleSaml.php         # Evaluates rules to match SAML roles to GLPI profiles
│   ├── Config/
│   │   ├── ConfigEntity.php # DB configuration loader & active parameters mapper
│   │   ├── ConfigForm.php   # Handles saving / UI settings renderers
│   │   └── ConfigItem.php   # Validator parameters logic helper
│   └── LoginFlow/
│       ├── Acs.php          # Controller class verifying SAMLResponse payloads
│       └── LoginFlowForm.php# Renders SAML buttons on the GLPI login page
├── templates/               # Twig layouts (logout page, configurations)
├── tests/                   # Automated unit test suite
├── hook.php                 # GLPI event handlers
└── setup.php                # Plugin lifecycle installation definition
```

---

### C. Database UML Schema & Descriptions

```mermaid
erDiagram
    glpi_plugin_samlsso_configs {
        int id PK
        varchar name
        tinyint is_active
        varchar conf_domain
        text idp_entity_id
        text idp_single_sign_on_service
        text idp_single_logout_service
        text idp_certificate
        text sp_certificate
        text sp_private_key
        tinyint enforce_sso
        int request_timeout
    }
    glpi_plugin_samlsso_loginstates {
        int id PK
        int userId FK
        varchar userName
        varchar sessionId
        varchar sessionName
        tinyint glpiAuthed
        tinyint samlAuthed
        timestamp loginTime
        timestamp lastClickTime
        longtext location
        text phase
        varchar clientIp
        varchar clientCountry
        varchar requestId
    }
    glpi_plugin_samlsso_claimmaps {
        int id PK
        int configs_id FK
        varchar target_type
        varchar glpi_field
        varchar saml_claim
        varchar default_value
        tinyint is_required
    }
    glpi_plugin_samlsso_excludes {
        int id PK
        varchar name
        text comment
        timestamp date_creation
        timestamp date_mod
        text ClientAgent
        text ExcludePath
        tinyint action
    }
    glpi_plugin_samlsso_configs ||--o{ glpi_plugin_samlsso_loginstates : tracks
    glpi_plugin_samlsso_configs ||--o{ glpi_plugin_samlsso_claimmaps : defines
```

#### Table Descriptions & Purpose:
1. **`glpi_plugin_samlsso_configs`:**
   Stores the static configurations of each Identity Provider, metadata URLs, certificates, keys, and security preferences.
2. **`glpi_plugin_samlsso_loginstates`:**
   Tracks the transient security phases of the active request chain. Helps match incoming SAML responses with outgoing requests to prevent replay and session-fixation attacks.
3. **`glpi_plugin_samlsso_claimmaps`:**
   Persists mappings between SAML assertion claims and target GLPI user fields used during Just-In-Time (JIT) provisioning.
4. **`glpi_plugin_samlsso_excludes`:**
   Stores matching routes, URLs, and client user-agents that are configured to bypass the SAML authentication flow.

---

### D. Plugin Object Model

The plugin's internal state machine coordinates configuration parameters with transient request validation using the following core classes:

* **`ConfigEntity`:** Instantiated to load specific configuration parameters from `glpi_plugin_samlsso_configs`. Validates certificates and compiles settings into standard configuration profiles passed to the underlying `php-saml` library.
* **`LoginState`:** Represents a row in `glpi_plugin_samlsso_loginstates`. Tracks properties like `$phase` (ranges from `PHASE_INITIAL` to `PHASE_LOGOFF`), client GeoIP address, request ID, and active PHP session details.
* **`LoginFlow`:** Coordinator triggered by post-init boot processes. Directs routing logic by checking bypass variables, calling `Exclude::isExcluded()`, and starting the redirection flow.
* **`Acs`:** Instantiated inside `/front/acs.php` to handle postback payloads. Uses the OneLogin library to process signatures, verifies `InResponseTo` against stored database states, and passes successfully mapped claims to `GlpiAuth`.
