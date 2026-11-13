# Claim Mapping, Presets, User Sync & JIT Import Rules

Once SAML signature verification succeeds, `samlSSO` turns the XML assertion into an authenticated GLPI user with the right **Profile**, **Entity**, and **Groups**. This page explains every step of that pipeline — including account-takeover safeguards, passive claim discovery, YAML presets, `Sync on Login`, and multi-value group rules.

---

## 1. How `samlSSO` Matches Users (and Prevents Local Account Takeover)

When an assertion arrives at `/plugins/samlsso/front/acs/{idpId}`, `User::getOrCreateUser()` searches for an existing GLPI user in this order:

1. **Username match:** Queries `glpi_users.name` matching the SAML **`NameId`** (locked to the `username` row in Claim Mapping), scoped to active external accounts bound to that IdP while failing closed on any local `Auth::DB_GLPI` / `'glpi'` collision.
2. **Mapped Email fallback *(when `Sync on Login` is enabled)*:** If not found by `name`, queries `glpi_useremails` matching the mapped **`email`** SAML claim for accounts bound to `(Auth::EXTERNAL, <idpId>)`.
3. **NameId-as-Email fallback *(when `Sync on Login` is enabled)*:** If `NameId` itself is an email address, queries `glpi_useremails` for `NameId`.

### Strict Account-Takeover (ATO) Protection
What happens if an external IdP (or a misconfigured partner tenant) sends `NameId = glpi` or an email matching a local `DB_GLPI` administrator?
* **Local and LDAP accounts are never hijacked at runtime:** `samlSSO` strictly binds SAML users to **`authtype = Auth::EXTERNAL` (`4`) and `auths_id = <idpId>`**.
* It **refuses** to authenticate or overwrite any local GLPI database user (`Auth::DB_GLPI`), any `Auth::LDAP` (`3`) account, any user bound to a *different* SAML IdP, or the built-in `glpi` super-admin account — failing closed with an explicit error log entry instead.
* **Migrating existing `Auth::LDAP` users to SAML?** Use the non-destructive, reversible CLI utility documented in **[Migrating Existing Users from LDAP to SAML](Migrating-Users-from-LDAP-to-SAML)** (`tools/migrate_ldap_users.php`) to re-bind existing `glpi_users` rows in-place with a signed rollback register while preserving 100% of ticket and asset foreign keys.

---

## 2. Passive Claim Discovery & Sanitized XML Viewer (Hidden Time-Saver!)

You do **not** have to guess whether your IdP sends `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress`, `mail`, or `email`:

1. Configure your IdP's endpoints and certificate first, enable **User JIT**, and perform **one test login**.
2. During every valid ACS response, `samlSSO` passively records two helpers for that IdP:
   * **Observed Claim Keys (`glpi_plugin_samlsso_observedclaims`):** Every attribute key name sent by the IdP is added to the autocomplete dropdown on the **Claim Mapping** tab! Mapped claims that have actually arrived from your IdP show a green **`✅ Observed`** badge; typos or attributes your IdP hasn't sent yet show **`⚠️ Unobserved`**.
   * **Sanitized SAML Response XML Structure:** Open the **Claim Mapping** tab, click **Mapping Tools** (top right), and click **View observed samlResponse XML**. `samlSSO` displays the exact XML structure of the last assertion with **all cryptographic keys, signatures, digests, and PII text values scrubbed**, so you can inspect attribute names and formats safely!

---

## 3. Built-In Claim Mapping Presets

Inside **Claim Mapping -> Mapping Tools -> Apply Preset**, selecting **Entra_id**, **Keycloak**, or **Okta** populates the mapping table in one click (keeping `username` locked to `NameId`):

| Target Type | GLPI Target Field | Entra ID (`entra_id.yml`) | Keycloak (`keycloak.yml`) | Okta (`okta.yml`) |
| :--- | :--- | :--- | :--- | :--- |
| `User Field` | `username` *(Locked, Required)* | `NameId` | `NameId` | `NameId` |
| `User Field` | `email` *(Required)* | `.../identity/claims/emailaddress` | `email` | `email` |
| `User Field` | `realname` *(Last Name)* | `.../identity/claims/surname` | `lastName` | `lastName` |
| `User Field` | `firstname` | `.../identity/claims/givenname` | `firstName` | `firstName` |
| `User Field` | `phone` | `.../identity/claims/telephonenumber` | `phone` | `primaryPhone` |
| `User Field` | `mobile` | `.../identity/claims/mobilephone` | `mobile` | `mobilePhone` |
| `User Field` | `jobtitle` | `.../identity/claims/jobtitle` | `jobTitle` | `title` |
| `User Field` | `country` | `.../identity/claims/country` | `country` | `countryCode` |
| `User Field` | `city` | `.../identity/claims/city` | `locality` | `city` |
| `User Field` | `street` | `.../identity/claims/streetaddress` | `street` | `streetAddress` |
| `Rule Field` | `groups` | `http://schemas.microsoft.com/ws/2008/06/identity/claims/groups` | `groups` | `groups` |

*(In the Entra ID column above, `.../` stands for `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/`.)*

---

## 4. `User Field` vs. `Rule Field` Reference

Every row in the **Claim Mapping** table has a **Target Type**:

### A. `User Field` (Writes Directly to the GLPI User Profile)
Supported `GLPI Target Field` options:
* **Core Identity & Contact:** `username` (locked to `NameId`), `email`, `realname` (surname), `firstname`, `phone`, `phone2`, `mobile`, `registration_number` (employee / badge ID), `comment`.
* **Title & Location Lookups:** `jobtitle` (auto-creates/links `UserTitle` dropdown), `country`, `city`, `street` (synced to the user's associated GLPI `Location` / address fields).

### B. `Rule Field` (Feeds Input Criteria into `JIT Import Rules`)
Supported `GLPI Target Field` options:
* `groups` -> feeds the **`SAML Claimed Groups`** (`samlClaimedGroups`) criterion (preserves full multi-value arrays when a user belongs to multiple IdP groups!).
* `jobtitle` -> feeds **`SAML Claimed JobTitle`** (`samlClaimedJobTitle`).
* `email` -> feeds **`User Email`** (`_useremails`).
* `username` -> feeds **`Username`** (`name`).
* `country`, `city`, `street` -> feed **`Country`**, **`City`**, and **`Street`** criteria.

> [!TIP]
> **What does `⚠️ Unused in Rules` mean?** If you map a `Rule Field` (for example `groups` or `country`) on the **Claim Mapping** tab, `samlSSO` checks whether at least one **active** rule in **Administration > Rules > JIT import rules** actually evaluates that criterion. If no active rule uses it yet, the row shows `⚠️ Unused in Rules` as a helpful reminder to create or activate your rule!

### Default Fallback Values & `Required` Checkbox
* **Default Fallback Value:** Used if the IdP omits that attribute or sends an empty value.
* **Required:** If checked and the claim is missing *and* has no fallback value, `samlSSO` aborts the login (`fail-closed`) instead of creating an incomplete user profile.

---

## 5. Configuring `JIT Import Rules` (`RuleSaml`)

GLPI users cannot log in unless they hold at least one **Profile** (e.g., `Self-Service`, `Technician`, `Super-Admin`) in an **Entity**. `samlSSO` integrates natively with GLPI's Rules Engine to assign **Entities**, **Profiles**, and **Groups** dynamically from SAML claims.

Navigate to **Administration > Rules > JIT import rules** (or click **JIT import rules** in the top menu of **Setup > Plugins > samlSSO**).

```mermaid
flowchart TD
    A["Validated SAML Assertion"] --> B["Extract User Fields & Rule Fields"]
    B --> C{"Run Active JIT Import Rules"}
    C -- "1 or more rules match" --> D["Apply Additive Entities, Profiles & Groups"]
    C -- "0 rules match" --> E["Fallback to GLPI Default Entity & Default Profile"]
    D --> F["Create User (JIT) or Update User (Sync on Login)"]
    E --> F
```

### Step-by-Step Example: Assigning `Technician` Profile from an IdP Group
1. On your IdP's **Claim Mapping** tab, ensure a row exists with:
   * **Target Type:** `Rule Field`
   * **GLPI Target Field:** `groups`
   * **SAML Response Claim Key:** `groups` *(or `http://schemas.microsoft.com/ws/2008/06/identity/claims/groups` for Entra ID)*
2. Go to **Administration > Rules > JIT import rules** and click **+ Add**:
   * **Name:** `IT Support -> Technician`
   * **Logical operator:** `and`
   * **Active:** `Yes`
3. Open the **Criteria** tab and click **+ Add a new criterion**:
   * **Criterion:** `SAML Claimed Groups` *(or `Imported group from an external directory`)*
   * **Condition:** **`contains`** or **`regular expression matches`** *(see important note below!)*
   * **Reason / Value:** Your group name or Entra ID Group Object UUID (e.g., `GLPI-Technicians` or `a1b2c3d4-...`).
4. Open the **Actions** tab and add:
   * `Entity` -> `Assign` -> `Root entity` *(required so the profile assignment has an entity target!)*
   * `Profiles` -> `Assign` -> `Technician`
   * *(Optional)* `Groups` -> `Assign` -> `IT Helpdesk`
5. Use the **Test** button on the rule list to dry-run sample claim values and verify rule matching before logging out!

### Crucial Caveats for `JIT Import Rules` & `Sync on Login`
* **Multi-Value Group Arrays:** Because users almost always belong to *multiple* groups in Entra ID, Keycloak, or Okta, `samlSSO` preserves all group values emitted by the IdP. Prefer **`contains`** or **`regular expression matches`** in rule criteria, and remember that in Entra ID, group claims over SAML typically arrive as **Group Object IDs (GUIDs)** unless configured to emit `sAMAccountName` / Cloud-only group display names.
* **Multiple Matching Rules Are Additive:** If Rule 1 assigns `Self-Service` and Rule 2 assigns `Technician`, the user receives **both** profiles. Make sure the logical engine isn't set to stop after the first rule if you intend multiple group rules to stack!
* **Fallback When Zero Rules Match:** If **no** active rule matches a new JIT user, `samlSSO` assigns GLPI's default Entity (`0`) and default Profile (`Profile::getDefault()`) so legitimate users aren't left with zero profiles unless a rule explicitly executes **"To be unaware of import"** (reject login).
* **How `Sync on Login` Behaves:**
  * When **Sync on Login** (`sync_on_login` on the **Security** tab) is **Off**: User fields and JIT rules run **only once** when the user is first created by **User JIT**. Manual profile/phone/title edits made later by a GLPI admin stay untouched.
  * When **Sync on Login** is **On**: Every SAML login diffs the user's mapped attributes (`email`, `realname`, `firstname`, `phone`, `mobile`, `registration_number`, `jobtitle`, location fields — while stripping protected internal columns like `password` and `authtype`) and **re-evaluates `JIT Import Rules`** to keep profiles and groups synchronized with your IdP.
