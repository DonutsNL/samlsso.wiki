# Migrating Existing GLPI Users from LDAP to SAML

When transitioning an organization from Active Directory / OpenLDAP (`Auth::LDAP`) to a cloud SAML 2.0 Identity Provider (Microsoft Entra ID, Okta, Keycloak, Ping, Google Workspace, etc.), administrators frequently ask:

> *"Why doesn't `samlSSO` automatically bind SAML logins to existing LDAP-imported accounts (`authtype = 3`), and how do I migrate those accounts without losing ticket history, asset assignments, or profile authorizations?"*

This guide explains the security boundaries behind `samlSSO`'s authentication-source binding (`ADR 0004`) and walks step-by-step through migrating existing `Auth::LDAP` users **non-destructively and reversibly** using the `tools/migrate_ldap_users.php` CLI utility.

---

## 1. Why Runtime LDAP Binding Is Blocked by Design (`ADR 0004`)

In GLPI Core (`src/Auth.php`), every `glpi_users` record carries an explicit authentication source tuple (`authtype`, `auths_id`):

| GLPI `authtype` Constant | Value | `auths_id` Target Table | Managed By |
| :--- | :---: | :--- | :--- |
| `Auth::DB_GLPI` | `1` | `0` (local password) | GLPI Core local database |
| `Auth::MAIL` | `2` | `glpi_authmails.id` | Mail server authentication |
| `Auth::LDAP` | `3` | `glpi_authldaps.id` | GLPI Core LDAP / Active Directory sync |
| `Auth::EXTERNAL` | `4` | `glpi_plugin_samlsso_configs.id` | **`samlSSO` Identity Provider** |

`samlSSO` strictly requires `authtype = 4 (Auth::EXTERNAL)` and `auths_id = <samlIdpId>` at login time and refuses to authenticate or overwrite `Auth::DB_GLPI`, `Auth::LDAP`, or accounts bound to a different SAML IdP:

1. **Cross-Tenant Account Takeover Prevention:** If a partner or external SAML IdP asserts an email address or `sAMAccountName` matching an internal Active Directory user, runtime `Auth::LDAP` hijacking would allow the external IdP to take over the internal user's GLPI session and ticket visibility.
2. **Split-Brain Background Sync Corruption (`AuthLDAP::getAllUsers()`):** GLPI Core's scheduled LDAP synchronization (`glpi/src/AuthLDAP.php`) queries users solely by `WHERE authtype = 3` (`Auth::LDAP`) or re-synchronizes active `glpi_authldaps` directories, overwriting attributes or marking accounts deleted (`is_deleted_ldap = 1`) behind `samlSSO`'s back.
3. **Why Cloning Duplicate `glpi_users` Rows Fails:** Creating a second `glpi_users` row alongside an existing `Auth::LDAP` row leaves ~80+ GLPI foreign-key tables (`glpi_tickets_users`, `glpi_computers`, `glpi_profiles_users`, `glpi_groups_users`, `glpi_itilfollowups`, etc.) attached to the old `users.id` while introducing duplicate `name` / `glpi_useremails` rows across GLPI Core.

Instead, `tools/migrate_ldap_users.php` performs a **controlled, offline, in-place migration** that preserves every `glpi_users.id` primary key and writes a **cryptographically signed JSON register** so the exact pre-migration state can be reverted with a single command.

---

## 2. How Non-Destructive In-Place Migration Works

```mermaid
flowchart LR
    A["1. Preview (--dry-run)"] --> B["2. Write 0600 HMAC-Signed Register (migrated_user_ids + snapshots)"]
    B --> C["3. Deactivate Colliding glpi_authldaps (is_active = 0)"]
    C --> D["4. Re-bind glpi_users In-Place (authtype = 4, auths_id = samlIdpId)"]
    D -. "Optional Rollback (--revert)" .-> E["Restore Exact Pre-Migration User & LDAP State"]
```

When executed with `--apply`:

1. **Pre-Migration Signed Register Written First:** Before touching a single database row, the script writes a mode-`0600` JSON register file to `files/_plugins/samlsso/migrations/` containing:
   - `migrated_user_ids`: flat array of every migrated `glpi_users.id` integer for fast auditing and scripting.
   - `users`: full pre-migration field snapshot (`name`, `authtype`, `auths_id`, `user_dn`, `user_dn_hash`, `sync_field`, `is_deleted_ldap`) keyed by user ID.
   - `ldap_servers`: pre-migration `is_active` state of any deactivated `glpi_authldaps` directory.
   - `hmac_sha256`: `HMAC-SHA256` signature computed with GLPI's `GLPIKey` (`config/glpicrypt.key`), preventing tampered or corrupted register files from executing during `--revert`.
2. **Active LDAP Sync Guard:** If the source `glpi_authldaps` directory currently has `is_active = 1`, `--apply` refuses to run unless `--deactivate-ldap-server` is explicitly passed (or the directory was already deactivated in **Setup > Authentication > LDAP directories**). The `glpi_authldaps` configuration row itself is **never deleted**.
3. **In-Place `glpi_users` Re-Binding:** Each eligible `Auth::LDAP` user row keeps its exact `glpi_users.id` (preserving 100% of tickets, followups, assets, groups, profiles, and saved searches), updates `authtype = 4` (`Auth::EXTERNAL`) and `auths_id = <samlIdpId>`, clears `user_dn`, `user_dn_hash`, `sync_field`, and `is_deleted_ldap = 0`, and records an audit entry via GLPI `Log::history()`.
4. **Automatic Collision Protection:** Any account colliding with a local `Auth::DB_GLPI` user, the built-in `glpi` super-admin, or an account already bound to the target SAML IdP is automatically skipped and reported.

---

## 3. Obtaining `migrate_ldap_users.php`

Release archives (`samlsso.zip` installed via the GLPI Marketplace) intentionally exclude administrative `tools/` scripts so CLI utilities are never exposed under web-accessible plugin paths unnecessarily.

Download `migrate_ldap_users.php` from the matching release tag or branch on GitHub onto your GLPI server (outside public web traffic or inside `plugins/samlsso/tools/` during maintenance):

```bash
cd /var/www/glpi
mkdir -p plugins/samlsso/tools
curl -fsSL https://raw.githubusercontent.com/DonutsNL/samlsso/1.3.2/tools/migrate_ldap_users.php \
  -o plugins/samlsso/tools/migrate_ldap_users.php
chmod 0640 plugins/samlsso/tools/migrate_ldap_users.php
```

> **Tip:** Run the script as your web server / PHP-FPM OS user (for example `www-data` or `apache`) so it can read `config/glpicrypt.key` and write register files under `files/_plugins/samlsso/migrations/` with matching ownership.

---

## 4. Choosing `--login-format=keep` vs. `--login-format=email`

Check what your SAML Identity Provider sends as `NameID` (or your mapped `username` claim in **Claim Mapping**):

| Your SAML `NameID` / Mapped Username | Recommended Flag | Behavior |
| :--- | :--- | :--- |
| Short username (`sAMAccountName`, e.g. `jdoe`) matching existing `glpi_users.name` | `--login-format=keep` *(default)* | Preserves existing `glpi_users.name` unchanged. |
| Email / UPN (e.g. `jdoe@corp.example.com`) while LDAP imported `sAMAccountName` (`jdoe`) | `--login-format=email` | Rewrites `glpi_users.name` to the user's primary `glpi_useremails` address (or default email) so SAML `NameID` matches on first login even when `Sync on Login` is disabled. Users without an email in `glpi_useremails` are safely skipped and listed. |

---

## 5. Step-by-Step Migration Walkthrough

### Step 1: Identify Your LDAP Directory ID and Target `samlSSO` IdP ID

- **LDAP Directory ID (`--ldap-id`):** Open **Setup > Authentication > LDAP directories** in GLPI and note the numeric **ID** of the directory (or pass `--ldap-id=all` to migrate users from every configured LDAP directory).
- **Target SAML IdP ID (`--saml-idp-id`):** Open **Setup > Plugins > samlSSO** (or **Setup > samlSSO**), ensure your target Identity Provider is **Active** and **Not in trashbin**, and note its numeric **ID** (shown in the list and in its `AcsUrl`: `/plugins/samlsso/front/acs/{id}`).

### Step 2: Run a Dry-Run Preview (Default — Zero Database Changes)

```bash
sudo -u www-data php /var/www/glpi/plugins/samlsso/tools/migrate_ldap_users.php \
  --ldap-id=1 \
  --saml-idp-id=2 \
  --login-format=email
```

Review the summary output:
- Verify the **Eligible to migrate** count and sample user transformations (`old name -> new name`).
- Check any **Skipped** counts (missing email when `--login-format=email`, colliding local/target accounts, or `--skip-deleted-ldap` if you do not want `is_deleted_ldap = 1` users migrated).
- Notice whether the tool warns about an **Active LDAP server (`is_active = 1`)**.

### Step 3: Execute the In-Place Migration (`--apply`)

Once satisfied with the dry-run preview, execute the migration and deactivate the colliding `glpi_authldaps` sync in one step:

```bash
sudo -u www-data php /var/www/glpi/plugins/samlsso/tools/migrate_ldap_users.php \
  --ldap-id=1 \
  --saml-idp-id=2 \
  --login-format=email \
  --deactivate-ldap-server \
  --apply
```

The script outputs the exact register filename saved in `files/_plugins/samlsso/migrations/`, for example:

```text
Signed register written: /var/www/glpi/files/_plugins/samlsso/migrations/ldap_to_saml_idp2_20261113_143000_a1b2c3d4.json
Migrated users: 342
```

### Step 4: Verify SAML Login

Have a migrated user sign in via SAML in a private/incognito browser window and confirm:
1. Their existing tickets, assets, groups, and profile assignments are intact.
2. In **Administration > Users**, their **Authentication** source now shows `External` bound to your `samlSSO` provider, and the **Historical** tab displays the migration log entry.

---

## 6. Inspecting Registers & Reverting a Migration

### Listing Saved Migration Registers

To view all signed register files stored on the GLPI instance (including timestamp, target IdP, count of `migrated_user_ids`, and live `GLPIKey` HMAC status):

```bash
sudo -u www-data php /var/www/glpi/plugins/samlsso/tools/migrate_ldap_users.php --list-registers
```

### Previewing a Rollback (`--revert` Dry-Run)

Pass either the bare filename inside `files/_plugins/samlsso/migrations/` or its full path without `--apply` to preview the rollback and verify its `GLPIKey` HMAC signature:

```bash
sudo -u www-data php /var/www/glpi/plugins/samlsso/tools/migrate_ldap_users.php \
  --revert=ldap_to_saml_idp2_20261113_143000_a1b2c3d4.json
```

### Executing the Rollback (`--revert --apply`)

To restore every user in `migrated_user_ids` back to their exact pre-migration `name`, `authtype = 3`, `auths_id`, `user_dn`, `user_dn_hash`, `sync_field`, and `is_deleted_ldap` values — and restore `is_active` on any `glpi_authldaps` server deactivated by that run:

```bash
sudo -u www-data php /var/www/glpi/plugins/samlsso/tools/migrate_ldap_users.php \
  --revert=ldap_to_saml_idp2_20261113_143000_a1b2c3d4.json \
  --apply
```

> **Safety Guarantees During `--revert`:**
> - **Cryptographic Integrity:** If a single byte of `migrated_user_ids`, `users`, or `ldap_servers` in the JSON register was modified, `hash_equals()` rejects the file before touching the database.
> - **Post-Migration Drift Guard:** Only users still bound to `(Auth::EXTERNAL, target_saml_idp_id)` are reverted; if an administrator manually converted a user to another authentication type after migration, that account is left untouched and reported as skipped.
> - **Audit Trail Preservation:** Reverting records a `Log::history()` entry on each restored user and writes `"reverted_at"` (re-signing the register HMAC) so `--list-registers` clearly indicates which runs have already been reverted.

---

## 7. CLI Reference Summary

| Option | Description |
| :--- | :--- |
| `--ldap-id=<ID\|all>` | Source `glpi_authldaps.id` integer or `all`. |
| `--saml-idp-id=<ID>` | Target active, non-deleted `glpi_plugin_samlsso_configs.id` (`1..999`). |
| `--login-format=keep\|email` | Keep `glpi_users.name` (`keep`, default) or rewrite to primary email (`email`). |
| `--deactivate-ldap-server` | Set `is_active = 0` on colliding `glpi_authldaps` directories during `--apply`. |
| `--skip-deleted-ldap` | Skip users currently marked `is_deleted_ldap = 1`. |
| `--dry-run` | Preview planned changes without modifying the database *(default)*. |
| `--apply` | Execute the migration or `--revert` against the database. |
| `--list-registers` | List all signed migration registers in `files/_plugins/samlsso/migrations/`. |
| `--revert=<register.json>` | Preview (or with `--apply`, execute) a rollback from a signed register file. |
| `--help`, `-h` | Print CLI usage instructions and link to this manual. |
