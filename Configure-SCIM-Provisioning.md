# Per-IdP SCIM 2.0 Provisioning (Beta)

Starting in **samlSSO v1.4.0**, each Identity Provider (IdP) configuration in GLPI can optionally expose its own isolated **RFC 7643 / RFC 7644 SCIM 2.0** provisioning endpoint.

> **Beta Status:** SCIM 2.0 provisioning is currently marked **Beta** in `v1.4.0`. Validate user attributes, group policies, and authorization rules in a staging environment before enabling automated directory push in production.

---

## 1. Why Use SCIM Alongside SAML 2.0?

SAML 2.0 Just-In-Time (JIT) provisioning only runs when a user interactively signs in through a browser. Adding SCIM 2.0 solves three operational gaps without relying on legacy LDAP background sync:

1. **Pre-login onboarding:** Newly hired users and their organizational groups exist in GLPI before they sign in for the first time (so tickets and assets can be assigned immediately).
2. **Immediate offboarding:** Disabling, unassigning, or deleting a user in your IdP pushes `active: false` or `DELETE /Users/{id}` to GLPI within minutes — immediately setting `is_active = 0`, revoking remember-me tokens (`glpi_usertokens` on GLPI 12 / `cookie_token` on GLPI 11), and forcing any active SAML browser sessions to `PHASE_FORCE_LOG` (`HTTP 401` on AJAX or redirect to `/index.php?noAuto=1`).
3. **Strict per-IdP tenant isolation:** Each IdP (`{idpId}`) has its own URL (`/plugins/samlsso/front/scim/v2/{idpId}`), its own Bearer token, and its own `glpi_plugin_samlsso_scimlinks` ownership boundary bound to `(authtype = Auth::EXTERNAL, auths_id = {idpId})`.

---

## 2. End-to-End Provisioning & Login Flow

```mermaid
sequenceDiagram
    autonumber
    participant IDP as Identity Provider (SCIM + SAML)
    participant SCIM as GLPI samlSSO SCIM v2 (/front/scim/v2/{idpId})
    participant RULES as GLPI JIT Import Rules (RuleSamlCollection)
    participant DB as GLPI Users & Groups (Auth::EXTERNAL)

    IDP->>SCIM: POST / PATCH /Users or /Groups (HTTPS + Bearer Token)
    SCIM->>SCIM: Verifies HTTPS, active IdP, CIDR allowlist, and SHA-256 Bearer digest
    SCIM->>SCIM: Maps RFC 7643 Core + Enterprise attributes (decoupled from SAML ClaimMap)
    SCIM->>RULES: Evaluates authorization rules (scimDepartment, groups, email, etc.)
    RULES-->>SCIM: Returns deterministic GLPI Profile & Entity assignments
    SCIM->>DB: Upserts User (Auth::EXTERNAL, auths_id = idpId), ScimLink & dynamic Groups
    SCIM-->>IDP: HTTP 201 Created / 200 OK (SCIM JSON Resource)
    IDP->>DB: Later interactive SAML 2.0 login matches existing (Auth::EXTERNAL, idpId) user
```

### Architectural Separation: Wire Mapping vs. Authorization Rules

`samlSSO` intentionally separates **wire attribute extraction** from **GLPI authorization**:

* **SAML Claim Mapping (`Claim Mapping` tab):** Translates SAML 2.0 XML `<Attribute>` names asserted during interactive browser login.
* **SCIM Wire Mapping (`ScimAttributeMapper`):** Automatically translates standard RFC 7643 Core (`urn:ietf:params:scim:schemas:core:2.0:User`, `Group`) and Enterprise (`urn:ietf:params:scim:schemas:extension:enterprise:2.0:User`) JSON payloads without requiring manual claim-map entries.
* **Shared Authorization Engine (`Administration > Rules > JIT import rules`):** Both SAML JIT and SCIM pass extracted attributes into `RuleSamlCollection` so GLPI `Profile` and `Entity` assignments remain 100% deterministic in one place.

---

## 3. Enabling SCIM on an Identity Provider

1. Open **Setup > Plugins > samlSSO** and select an existing saved Identity Provider configuration.
2. Open the **SCIM** (`Beta`) tab.
3. Copy the read-only **SCIM 2.0 Base URL**:
   ```text
   https://glpi.example.com/plugins/samlsso/front/scim/v2/{idpId}
   ```
4. Configure **SCIM Token Source**:
   * **Database (SHA-256 Digest) *(Default)*:** Click **Generate / Rotate Bearer Token**, confirm in the modal, and copy the generated `scim_...` token immediately. Only its irreversible 64-character `SHA-256` hex digest is stored in `glpi_plugin_samlsso_configs.scim_token_hash`; the plaintext token is never stored and cannot be viewed again.
   * **Environment Variable (`env`):** Enter the name of a server environment variable (for example `SAMLSSO_SCIM_TOKEN_IDP1`) holding a secret of **at least 32 characters**.
   * **PHP Define / Constant (`define`):** Enter the name of a PHP constant defined in `config/local_define.php` holding a secret of **at least 32 characters**.
5. Choose your **Group Provisioning Policy** and **Deprovisioning Action** (see sections below).
6. Optionally restrict **Allowed Source IPs / CIDRs** (one IPv4/IPv6 address or CIDR block per line).
7. Toggle **Enable SCIM 2.0** (`scim_enabled`) to **Yes** and click **Save**.

> **HTTPS & Reverse Proxy Requirement:** `ScimAuthenticator` rejects plain HTTP requests with `HTTP 403 Forbidden`. If TLS is terminated at a reverse proxy (Nginx, Traefik, Caddy, HAProxy, AWS ALB), configure `Request::setTrustedProxies()` / GLPI proxy headers and enable **Requests Proxied** (`proxied`) on the **Transit** tab so `$request->isSecure()` and `scim_allowed_ips` evaluate client TLS and IP headers accurately. See **[Docker, Containers & Reverse Proxies](Enable-samlSSO-inside-Docker-containers)**.
>
> **Apache CGI / PHP-FPM `Authorization` Header Note:** Some Apache + PHP-FPM setups strip `Authorization` by default unless `CGIPassAuth On` (Apache 2.4.13+) or `SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1` is enabled in the virtual host.

---

## 4. Supported SCIM Endpoints & Attribute Reference

### Supported Endpoints (per `{idpId}`)

| Endpoint | Methods | Notes |
| :--- | :--- | :--- |
| `/ServiceProviderConfig` | `GET` | Advertises `patch: true`, `filter: true` (`maxResults: 200`), `bulk: false`, `sort: false` |
| `/Schemas`, `/ResourceTypes` | `GET` | Standard RFC 7643 Core User, Enterprise User, and Group metadata |
| `/Users`, `/Users/{id}` | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` | Supports `filter` on `userName`, `externalId`, `id`, `active`, `displayName`, and `emails.value` |
| `/Groups`, `/Groups/{id}` | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` | Governed by `scim_group_policy` (`404` when set to `disabled`) |

### Standard SCIM -> GLPI User Mapping

| SCIM 2.0 Attribute | GLPI Target / Rule Criterion |
| :--- | :--- |
| `userName` | `glpi_users.name` (required) |
| `externalId` | `glpi_plugin_samlsso_scimlinks.external_id` |
| `active` | `glpi_users.is_active` (`false` triggers session revocation) |
| `name.givenName` / `name.familyName` | `glpi_users.firstname` / `glpi_users.realname` *(parsed from `displayName` if omitted)* |
| `emails` (primary or `type eq "work"`) | `glpi_useremails` (`is_default = 1`) + rule criterion `_useremails` |
| `phoneNumbers` (`work` / `mobile`) | `glpi_users.phone` / `glpi_users.mobile` |
| `title` | `glpi_users_usertitles` (`UserTitle` dropdown) + rule criterion `samlClaimedJobTitle` |
| `EnterpriseUser.employeeNumber` | `glpi_users.registration_number` + rule criterion `scimEmployeeNumber` |
| `EnterpriseUser.department` | Rule criterion `scimDepartment` |
| `EnterpriseUser.organization` | Rule criterion `scimOrganization` |
| `EnterpriseUser.division` | Rule criterion `scimDivision` |
| `EnterpriseUser.costCenter` | Rule criterion `scimCostCenter` |

---

## 5. Group Provisioning Policies (`scim_group_policy`)

Unlike SAML assertions (which only assert group names at login time), SCIM `/Groups` push operations manage group lifecycles directly. Choose the mode that matches how you administer GLPI groups:

| Policy Mode | Behavior on `/Groups` Push | Behavior on `DELETE /Groups/{id}` |
| :--- | :--- | :--- |
| **Create & Manage Groups** (`create_scoped`, default) | Links an existing GLPI group matching `displayName` in Root entity (`entities_id = 0`, `is_recursive = 1`) if unowned by another IdP, or creates a new organizational group if none exists. Syncs memberships as `is_dynamic = 1`. | Removes the `ScimLink` record and dynamic (`is_dynamic = 1`) memberships for this IdP's users. **Never deletes the `glpi_groups` row** (preserving ticket/SLA history) and **never touches manual (`is_dynamic = 0`) memberships**. |
| **Link Existing GLPI Groups Only** (`link_existing`) | Only links and syncs `is_dynamic = 1` memberships for groups that an administrator has already pre-created in GLPI; returns `404` rather than creating arbitrary new groups. | Same non-destructive unlink as above. |
| **Disabled (Users Only)** (`disabled`) | `/Groups` endpoints return `HTTP 404 Not Found`. | `/Groups` endpoints return `HTTP 404 Not Found`. |

---

## 6. User Offboarding & Account Protection Guarantees

* **Zero Local / Cross-IdP Account Takeover:** `ScimUserService` refuses (`HTTP 409 Conflict`, `scimType: "mutability"`) to overwrite or link any local GLPI account (`Auth::DB_GLPI`), the built-in `glpi` super-admin account, any `Auth::LDAP` account, or any external user bound to a different `auths_id`. *(To migrate legacy `Auth::LDAP` users first, see **[Migrating Existing Users from LDAP to SAML](Migrating-Users-from-LDAP-to-SAML)**.)*
* **Non-Destructive Deprovisioning (`scim_deprovision`):**
  * **Disable User & Force Logoff (`disable`, default):** Sets `is_active = 0`, revokes remember-me tokens, and marks active `LoginState` rows `PHASE_FORCE_LOG (6)` while preserving historical tickets and audit logs.
  * **Move to Trashbin, Disable & Force Logoff (`trashbin`):** Performs all actions in `disable` and additionally sets `is_deleted = 1` on `glpi_users` upon `DELETE /Users/{id}` (never hard-purging `glpi_users`).

---

## 7. Identity Provider Quick-Setup Notes

### Microsoft Entra ID (Azure AD)
1. Open **Microsoft Entra admin center > Enterprise applications > [Your GLPI App] > Provisioning**.
2. Set **Provisioning Mode** to **Automatic**.
3. Under **Admin Credentials**:
   * **Tenant URL:** `https://glpi.example.com/plugins/samlsso/front/scim/v2/{idpId}`
   * **Secret Token:** Paste the generated `scim_...` Bearer token.
4. Click **Test Connection** (Entra ID issues a `GET /Users?filter=userName eq "..."` probe), then **Save**.
5. Ensure `userPrincipalName` (or whichever identifier matches your SAML `NameID` / username) is mapped to SCIM `userName` so SAML logins and SCIM records resolve to the exact same `glpi_users.name`.

### Okta
1. In your Okta SAML 2.0 App integration, enable **SCIM Provisioning** under **General**.
2. Under **Provisioning > Integration**:
   * **SCIM connector base URL:** `https://glpi.example.com/plugins/samlsso/front/scim/v2/{idpId}`
   * **Unique identifier field for users:** `userName`
   * **Supported provisioning actions:** Enable *Push New Users*, *Push Profile Updates*, and *Push Groups* (if using `create_scoped` or `link_existing`).
   * **Authentication Mode:** **HTTP Header** (`Authorization: Bearer <token>`).

### Authentik / JumpCloud / OneLogin / Keycloak SCIM Plugins
* Point the SCIM 2.0 Base URL to `https://glpi.example.com/plugins/samlsso/front/scim/v2/{idpId}` with Bearer authentication, ensure HTTPS is used end-to-end, and align SCIM `userName` with the username claim sent during SAML login.
