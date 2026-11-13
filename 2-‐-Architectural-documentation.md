# Architecture, State Machine & Database Reference (v1.3.2+)

This page documents the internal engineering architecture of `samlSSO`, including its **9-phase security state machine**, **Domain Architecture Decision Records (ADRs)**, **runtime sequence flows**, **directory layout**, and **database schema**.

*(Full domain ADRs live in the repository under [`docs/ADR/0000`–`0008`](https://github.com/DonutsNL/samlsso/tree/main/docs/ADR) and are continuously verified by automated tests via `php tests/RunAllTests.php`.)*

---

## 1. Non-Negotiable Architectural Principles (`ADR 0001`–`0008`)

| ADR | Domain | Core Principle |
| :--- | :--- | :--- |
| **0001** | **Security State Machine & Solicited Flow** | Every login transitions through the 9-phase `LoginState` machine. Raw unsolicited assertions are **never** accepted directly; portal clicks are converted via the **Double-Pass Solicited Flow** (`PHASE_INITIAL` -> `performSamlIdpRequest()` -> `PHASE_SAML_ACS` -> `Acs`). Redirect targets are stored server-side only (`REDIRECT`), keeping SAML `RelayState` strictly for internal flow correlation (`$flowToken`). |
| **0002** | **GLPI Core Delegation & Single Clock** | Never duplicate GLPI Core responsibilities. `request_timeout` covers only the unauthenticated `AuthnRequest -> ACS` handshake (dropping expired attempts onto `/index.php?noAuto=1`), while authenticated session lifetime belongs 100% to GLPI (`session.gc_maxlifetime`). All timestamps and retention cutoffs use PHP's runtime clock (`date('Y-m-d H:i:s')`). |
| **0003** | **Cryptography & Secret Management** | Honor configured `php-saml` `strict` & `security_*` flags while surfacing prominent UI warnings whenever `strict` is off. Encrypt DB-stored SP private keys via `GLPIKey`, support external `file` (outside `GLPI_ROOT`), `env`, and `define` key sources, omit raw keys from JSON exports, and enforce NIST floors (`RSA >= 2048`, `ECDSA P-256/384/521`, `SHA-256+`). |
| **0004** | **Fail-Closed Provisioning & ATO Protection** | Reject inactive, deleted, or out-of-range IdPs. Bind SAML accounts strictly to `Auth::EXTERNAL` + `auths_id = $idpId`; never link or overwrite `Auth::DB_GLPI` local users or `glpi` super-admin. Strip protected fields during `sync_on_login`, and require constant-time `hash_equals()` secret verification for `?bypass=1`. |
| **0005** | **Configuration Engine & Request Caching** | Maintain 1:1 field parity across `ConfigEntity` constants, SQL columns, `ConfigDefaultTpl`, `ConfigItem` validators, and `$exportFields`, backed by request-level `$dbRowCache`. |
| **0006** | **Minimalist UI & Sanitized Popovers** | Follow GLPI's native Bootstrap / Tabler aesthetic without promotional bloat. Render diagnostic tables and validation hints inside sanitized Bootstrap popovers (`SamlSsoPopoverManager`). |
| **0007** | **Lifecycle, Migrations & Sanity Checks** | Install/uninstall `PLUGIN_SAMLSSO_CLASSES` deterministically, flush DDL via `$migration->migrationOneTable()`, verify post-install schema integrity via `SanityChecker::check()`, and keep all `__()` calls static string literals. |
| **0008** | **Coarse-Grained Structure & Dual Core Compat** | Isolate GLPI 11 (untyped) vs. GLPI 12 (typed) core property differences inside `src/Compat/`, compute web paths at call time (`samlsso_webdir()`), and run process-isolated compliance & unit suites (`tests/RunAllTests.php`). |

---

## 2. The 9-Phase `LoginState` Machine (`src/LoginState.php`)

Every browser handshake is tracked in `glpi_plugin_samlsso_loginstates` across nine explicit phases:

```mermaid
stateDiagram-v2
    [*] --> Phase1: Browser hits GLPI (post_init)
    Phase1: 1 - PHASE_INITIAL
    Phase2: 2 - PHASE_SAML_ACS (Expected)
    Phase3: 3 - PHASE_SAML_AUTH
    Phase4: 4 - PHASE_GLPI_AUTH
    Phase6: 6 - PHASE_FORCE_LOG
    Phase7: 7 - PHASE_TIMED_OUT
    Phase8: 8 - PHASE_LOGOFF
    Phase9: 9 - PHASE_ERROR

    Phase1 --> Phase2: AuthnRequest sent to IdP
    Phase8 --> Phase2: Re-login AuthnRequest
    Phase2 --> Phase3: Valid SAMLResponse and InResponseTo at ACS
    Phase2 --> Phase7: Exceeded request_timeout
    Phase2 --> Phase9: Signature, Replay, or Assertion failure
    Phase3 --> Phase4: User matched or JIT provisioned and session initialized
    Phase3 --> Phase9: ATO collision or Missing required claim
    Phase4 --> Phase6: Admin clicks Force Logoff and Disable
    Phase4 --> Phase8: User signs out (SLO or Local)
    Phase6 --> Phase8: Next request destroys session (/index.php?noAuto=1)
    Phase7 --> Phase8: Redirected cleanly to /index.php?noAuto=1
```

*(Note: Phase `5` (`PHASE_EXCLUDED` / Reserved) is reserved in the enum; excluded paths fast-exit via `Exclude::isExcluded()` prior to writing DB rows.)*

### Security Protections Built into `LoginState` & `Acs`
* **Replay Protection:** `Acs` records every processed SAML Response/Assertion ID in `glpi_plugin_samlsso_loginstates` and rejects any duplicate ID across sessions.
* **Stateless ACS Boot & `SameSite=Strict` Cookie Handoff:** `setup.php` registers `/front/acs/` and `/front/logout` via `SessionManager::RegisterPluginStatelessPath()`, instructing GLPI 11/12's `SessionStart` listener to disable cookies (`ini_set('session.use_cookies', '0')`) on incoming SAML callbacks while keeping all admin configuration routes protected behind GLPI's standard firewall and `Session::checkRight('config', ...)`. `Acs` correlates the response strictly against `glpi_plugin_samlsso_loginstates` (`InResponseTo` + `hash_equals()` on `RelayState` `$flowToken`). Only after cryptographic and state-machine validation succeeds does `LoginFlow::performGlpiLogin()` re-enable cookies (`ini_set('session.use_cookies', 1)`), mint a fresh stateful GLPI session (`Session::start()` + `Session::init($auth)`), rebind `sessionId` in `LoginState`, and emit an **`HTTP 200 OK` `<meta http-equiv="refresh">`** response (`performBrowserRedirect()`) to reset the cross-site request chain so `session.cookie_samesite = "Strict"` (and `"Lax"`) cookies survive cleanly.
* **Open-Redirect Hardening:** `LoginState::getSafeRedirect()` strictly permits internal relative GLPI paths and blocks external schemes/domains (`https://evil.example`).
* **Conditional Log Redaction:** Sensitive SAML XML and PII are redacted in log files unless `debug` is explicitly enabled on that IdP.

---

## 3. Runtime Execution Sequences

### A. Solicited Redirection & Assertion Consumer Service (`Acs`)
```mermaid
sequenceDiagram
    autonumber
    actor User as User Browser
    participant Flow as LoginFlow (post_init)
    participant DB as glpi_plugin_samlsso_loginstates
    participant IDP as Identity Provider
    participant ACS as SamlSsoController (Acs)

    User->>Flow: Visits GLPI (button, @domain, Enforce SSO, or ?samlIdpId=X)
    Flow->>DB: Writes Phase 1 to Phase 2 (stores RequestID, IdP ID, loginTime, safe redirect)
    Flow-->>User: HTTP 302 Redirect to IdP SSO URL (AuthnRequest and RelayState flowToken)
    User->>IDP: Authenticates at IdP
    IDP-->>User: Auto-POST HTML form to /plugins/samlsso/front/acs/{idpId}
    User->>ACS: HTTP POST SAMLResponse and RelayState
    ACS->>DB: Resolves LoginState, checks Phase 2, request_timeout, and replay ID
    alt Unsolicited POST (no Phase 2 state)
        ACS->>DB: Creates fresh Phase 2 Solicited State
        ACS-->>User: HTTP 302 Redirect to IdP SSO URL (Double-Pass Solicited Flow)
    else Valid Solicited State
        ACS->>ACS: Verifies XML signatures, decrypts assertion, records ObservedClaims
        ACS->>DB: Updates Phase to 3 (PHASE_SAML_AUTH)
        ACS->>ACS: User provisioning, RuleSamlCollection, re-enable cookies and Session.init()
        ACS->>DB: Rebinds new sessionId and updates Phase to 4 (PHASE_GLPI_AUTH)
        ACS-->>User: HTTP 200 OK meta-refresh to validated internal GLPI target (resets cross-site chain)
    end
```

### B. User Resolution, JIT Provisioning & `RuleSaml` Pipeline
```mermaid
flowchart TD
    A["Verified SAML Assertion"] --> B["ClaimMapEntity: Extract User & Rule Claims"]
    B --> C{"Existing User Found by NameId or Email?"}
    C -- "Yes" --> D{"Is User Auth::EXTERNAL for this IdP?"}
    D -- "No (DB_GLPI / glpi / other IdP)" --> E["Block Login (ATO Protection - Phase 9)"]
    D -- "Yes" --> F{"Is sync_on_login Enabled?"}
    F -- "Yes" --> G["Diff & Update Allowed User Fields + Re-run RuleSaml"]
    F -- "No" --> H["Establish GLPI Session (Phase 4)"]
    G --> H
    C -- "No" --> I{"Is user_jit Enabled?"}
    I -- "No" --> J["Reject Login (User Not Found - Phase 9)"]
    I -- "Yes" --> K["Evaluate RuleSamlCollection Criteria"]
    K --> L["Assign Entities, Profiles & Groups (or Default Fallback)"]
    L --> M["Create Auth::EXTERNAL User Bound to IdP ID"]
    M --> H
```

---

## 4. Plugin Directory Structure (v1.3.2)

```text
plugins/samlsso/
├── config/
│   └── mapping_presets/          # Built-in YAML claim presets (entra_id.yml, keycloak.yml, okta.yml)
├── docs/
│   ├── ADR/                      # Domain Architecture Decision Records (0000–0008)
│   └── CONTRIBUTING.md           # Coding, testing, and ADR governance guide
├── locales/                      # Gettext .po/.mo translations & samlsso.pot
├── public/css/                   # Plugin stylesheet (samlSSO.css)
├── src/
│   ├── Compat/                   # Dual GLPI 11 (untyped) / GLPI 12 (typed) compatibility base classes
│   ├── Config/
│   │   ├── ConfigDefaultTpl.php  # Canonical default configuration template (1:1 column parity)
│   │   ├── ConfigEntity.php      # Validated configuration model, GLPIKey crypto, php-saml builder
│   │   ├── ConfigForm.php        # Admin UI renderer, JSON Backup/Restore, SP Keypair Generator
│   │   └── ConfigItem.php        # Per-field validators, certificate/proxy/timezone diagnostics
│   ├── ClaimMap/                 # ClaimMapEntity, ClaimMapItem, PresetLoader
│   ├── Controller/
│   │   └── SamlSsoController.php # Symfony routes (/front/acs/{id}, /front/logout/{id}, /front/meta/{id}, admin routes)
│   ├── LoginFlow/
│   │   ├── Acs.php               # Assertion Consumer Service validator & Double-Pass Solicited handler
│   │   ├── Auth.php              # GLPI Core Auth/Session bridge
│   │   ├── Meta.php              # SP XML Metadata responder (gated behind Debug mode)
│   │   └── User.php              # User lookup, ATO protection, JIT creation, sync_on_login, RuleSaml handler
│   ├── Utility/
│   │   ├── GeoIPReader.php       # Privacy-preserving offline IP-to-country lookup
│   │   ├── GeoIPUpdater.php      # HTTPS cURL updater with atomic file replacement
│   │   └── SanityChecker.php     # Post-install table & column integrity verifier
│   ├── ClaimMap.php              # CommonDBTM model for glpi_plugin_samlsso_claimmaps
│   ├── Config.php                # CommonDBTM model for glpi_plugin_samlsso_configs & request caches
│   ├── CronTask.php              # Automatic actions: cleanSessionSAML & updateGeoIP
│   ├── Exclude.php               # CommonDropdown model for URI/User-Agent SSO exclusions
│   ├── LoginFlow.php             # Coordinator for post_init routing, bypass, login buttons, and SLO
│   ├── LoginState.php            # 9-phase state machine model for glpi_plugin_samlsso_loginstates
│   ├── ObservedClaim.php         # CommonDBTM model recording passively observed IdP claim keys
│   ├── RuleSaml.php              # JIT Import Rule criteria & actions definition
│   ├── RuleSamlCollection.php    # GLPI RuleCollection integration
│   └── compat.php                # Runtime selector loading GLPI 11 vs GLPI 12 Compat classes
├── templates/                    # Twig templates (configForm/, loginScreen, logout, loggedOut, error screens)
├── tests/                        # Process-isolated unit & ADR compliance test suite (RunAllTests.php)
├── tools/                        # CLI helpers (generateCert.sh, generatePot.sh, mkzip.sh, reinstall.php, update_geoip.php)
├── hook.php                      # Install/uninstall lifecycle & GLPI hook callbacks
└── setup.php                     # Plugin bootstrap, stateless route registration, enforcement POST guard
```

---

## 5. Database Schema (`glpi_plugin_samlsso_*`)

```mermaid
erDiagram
    glpi_plugin_samlsso_configs {
        int id PK
        varchar name
        varchar conf_domain
        varchar conf_icon
        varchar conf_icon_url
        varchar login_header_text
        tinyint enforce_sso
        tinyint proxied
        tinyint strict
        tinyint debug
        tinyint user_jit
        tinyint sync_on_login
        int request_timeout
        int inactivity_timeout
        text sp_certificate
        text sp_private_key
        varchar sp_private_key_source
        varchar sp_nameid_format
        varchar idp_entity_id
        varchar idp_single_sign_on_service
        varchar idp_single_logout_service
        text idp_certificate
        text requested_authn_context
        varchar requested_authn_context_comparison
        tinyint force_authn
        text saml_xml_structure
        tinyint is_active
        tinyint is_deleted
    }
    glpi_plugin_samlsso_loginstates {
        int id PK
        int idpId FK
        int userId FK
        varchar userName
        varchar sessionId
        tinyint glpiAuthed
        tinyint samlAuthed
        timestamp loginTime
        timestamp lastClickTime
        longtext location
        int phase
        varchar clientIp
        varchar clientCountry
        varchar samlRequestId
        varchar samlResponseId
        longtext loginFlowTrace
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
    glpi_plugin_samlsso_observedclaims {
        int id PK
        int configs_id FK
        varchar claim_key
        timestamp last_seen
    }
    glpi_plugin_samlsso_excludes {
        int id PK
        varchar name
        text ClientAgent
        text ExcludePath
        tinyint action
    }

    glpi_plugin_samlsso_configs ||--o{ glpi_plugin_samlsso_loginstates : "tracks handshakes"
    glpi_plugin_samlsso_configs ||--o{ glpi_plugin_samlsso_claimmaps : "maps claims"
    glpi_plugin_samlsso_configs ||--o{ glpi_plugin_samlsso_observedclaims : "discovers keys"
```

1. **`glpi_plugin_samlsso_configs`:** Stores each IdP configuration, endpoints, X.509 certificates, `GLPIKey`-encrypted (or externally referenced) SP private key settings, security flags, and the PII-scrubbed `saml_xml_structure` preview.
2. **`glpi_plugin_samlsso_loginstates`:** Tracks active and historical 9-phase authentication handshakes, replay-protection `samlRequestId` / `samlResponseId` tokens, offline-resolved `clientCountry`, and serialized `loginFlowTrace` diagnostics.
3. **`glpi_plugin_samlsso_claimmaps`:** Persists per-IdP mappings from incoming SAML claim names to GLPI `user_field` columns and `rule_field` criteria.
4. **`glpi_plugin_samlsso_observedclaims`:** Passively catalogs attribute names seen in valid assertions per IdP to power autocomplete and `Observed` / `Unobserved` status badges.
5. **`glpi_plugin_samlsso_excludes`:** Stores path and `User-Agent` bypass patterns managed under **Setup > Dropdowns > samlSSO exclusions**.

---

<details>
<summary><strong>Historical Visual Call-Graph Diagrams (Reference)</strong></summary>

### LoginFlow Diagrams
<img width="749" height="916" alt="LoginFlow diagram 1" src="https://github.com/user-attachments/assets/8116ca6a-4d30-41cc-86c9-93c981db1368" />
<img width="779" height="1043" alt="LoginFlow diagram 2" src="https://github.com/user-attachments/assets/947d044e-525e-4f85-8e29-75b5823a6d0b" />
<img width="520" height="479" alt="LoginFlow diagram 3" src="https://github.com/user-attachments/assets/3eb4e174-d864-4225-bb07-669f0bf62bbd" />

### ACS Flow Diagrams
<img width="607" height="1036" alt="ACS Flow diagram 1" src="https://github.com/user-attachments/assets/248d8314-2a8c-4901-89e3-eea5a9214eae" />
<img width="730" height="610" alt="ACS Flow diagram 2" src="https://github.com/user-attachments/assets/9a5a5547-313e-4364-b84c-4fd874af303a" />
<img width="486" height="693" alt="ACS Flow diagram 3" src="https://github.com/user-attachments/assets/15e134ae-3291-47c4-bb4f-4ef2a55f088d" />

### Claims Mapping Diagram
<img width="1324" height="857" alt="Claims mapping diagram" src="https://github.com/user-attachments/assets/e7b52c26-e9f2-4a78-b966-eb4c750590ce" />

</details>
