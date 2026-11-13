# Configure Microsoft Entra ID, Okta, Google Workspace & ADFS

This guide provides complete, copy-pasteable configuration blueprints for **Microsoft Entra ID (Azure AD)**, **Okta**, **Google Workspace**, and **Microsoft ADFS** — showing both the **IdP Console settings** and the exact **tab-by-tab `samlSSO` settings** in GLPI.

Looking for another Identity Provider or want to understand how `Strict` mode and certificates interact under the hood?
* **[Keycloak Setup Guide](Configure-Keycloak)**
* **[Ping Identity, Authentik, OneLogin & JumpCloud Setup Guides](Configure-Ping-Authentik-OneLogin-and-JumpCloud)**
* **[WatchGuard AuthPoint Setup Guide](Configure-Watchguard-AuthPoint)**
* **[Under the Hood: `onelogin/php-saml`, `Strict` Mode & Certificate Dependencies](PhpSaml-Configuration-and-Dependencies)**

---

## Major IdP Quick-Reference Matrix

Before diving into a specific provider, keep one universal rule in mind: **GLPI's SP `Entity ID` always ends with a trailing slash `/`** (e.g., `https://glpi.example.com/`). Always use the **Copy** button on `samlSSO`'s **Service provider** tab so `Audience` validation matches character-for-character.

| Identity Provider | Default IdP `Entity ID` Format | What the IdP Signs by Default | Recommended `REQ AUTHN CONTEXT` | `Claim Mapping` Preset | Key Provider Quirk |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Microsoft Entra ID** | `https://sts.windows.net/<tenant-id>/` *(has trailing `/`)* | `<Assertion>` only | **`none`** | `Entra_id` | Requesting `PasswordProtectedTransport` causes `AADSTS75011` with Windows Hello / passkeys. |
| **Okta** | `http://www.okta.com/<app-id>` *(uses literal `http://`!)* | `<Assertion>` only *(or both)* | **`none`** | `Okta` | Do **not** change `http://www.okta.com/...` to `https://` — it is an identifier URI, not a URL. |
| **Google Workspace** | `https://accounts.google.com/o/saml2?idpid=<id>` | `<Assertion>` *(if "Signed response" unchecked)* | **`none`** | `Keycloak` or `Okta` | Checking *"Signed response"* signs **only** `<Response>` (not `<Assertion>`); leave `Start URL` blank. |
| **Microsoft ADFS** | `http://<adfs-fqdn>/adfs/services/trust` *(uses `http://`!)* | `<Assertion>` only | **`none`** | `Entra_id` | Keep `LOWER CASE ENCODING = On`; `none` allows Windows Integrated / Kerberos (`WIA`) logins. |
| **[Keycloak](Configure-Keycloak)** | `https://<host>/realms/<realm>` *(no trailing `/`)* | Both `<Response>` & `<Assertion>` | **`none`** | `Keycloak` | Deduplicate default client scope mappers so attributes are not emitted twice. |
| **[PingOne / PingFederate](Configure-Ping-Authentik-OneLogin-and-JumpCloud)** | Custom / `https://auth.pingone.../<env>` | `<Assertion>` *(configurable)* | **`none`** | `Okta` / Custom | Use whole-assertion encryption if encrypting — never per-attribute `<EncryptedAttribute>`. |
| **[Authentik](Configure-Ping-Authentik-OneLogin-and-JumpCloud)** | `https://<host>` or custom Issuer | `<Assertion>` *(when Signing Cert set)* | **`none`** | `Entra_id` or `Keycloak` | You **must** select a *Signing Certificate* on the Authentik SAML Provider or responses aren't signed! |
| **[OneLogin / JumpCloud](Configure-Ping-Authentik-OneLogin-and-JumpCloud)** | `https://app.onelogin.com/saml/metadata/<id>` | `<Assertion>` only | **`none`** | `Okta` / `Keycloak` | Ensure Group / MemberOf attribute sends multi-valued `<AttributeValue>` entries. |
| **[WatchGuard AuthPoint](Configure-Watchguard-AuthPoint)** | `https://sp.authpoint.watchguard.com/<id>` | `<Assertion>` only | **`none`** | `Keycloak` | Remember to attach the GLPI SAML resource to an AuthPoint Authentication Policy. |

---

## Pre-Flight Steps in GLPI (Applies to All Providers)

1. Go to **Setup > General > General setup** and confirm **URL of the application** is your external HTTPS URL (e.g., `https://glpi.example.com`).
2. Go to **Setup > Plugins > samlSSO**, click **+ Add**, enter a **Friendly Name**, and click **Add**.
3. Open your new profile (assume its row ID is `1` in the examples below), go to the **Service provider** tab, click **Generate Keypair** (`RSA`, `2048` or `4096` bits, `SHA-256`) to replace the default `withlove.from.donuts.nl` example certificate, and click **Save**.
4. Keep the **Service provider** tab open to copy:
   * **Entity ID:** `https://glpi.example.com/` *(note the trailing `/`!)*
   * **AcsUrl:** `https://glpi.example.com/plugins/samlsso/front/acs/1`
   * **SloUrl:** `https://glpi.example.com/plugins/samlsso/front/logout/1`

---

## 1. Microsoft Entra ID (Azure AD)

### Step A: Configure Enterprise Application in Entra Admin Center
1. Sign in to [entra.microsoft.com](https://entra.microsoft.com) -> **Identity > Applications > Enterprise applications** -> **+ New application** -> **+ Create your own application**.
2. Name it `GLPI`, choose **Integrate any other application you don't find in the gallery (Non-gallery)**, and click **Create**.
3. Go to **Single sign-on** -> select **SAML**.
4. Edit **Section 1 — Basic SAML Configuration**:
   * **Identifier (Entity ID):** `https://glpi.example.com/` *(include the trailing `/`!)*
   * **Reply URL (Assertion Consumer Service URL):** `https://glpi.example.com/plugins/samlsso/front/acs/1`
   * **Sign on URL** *(Recommended for MyApps portal tiles)*: `https://glpi.example.com/?samlIdpId=1`
   * **Logout URL (Optional):** `https://glpi.example.com/plugins/samlsso/front/logout/1`
5. In **Section 2 — Attributes & Claims**:
   * Entra's default WS-Federation claims (`emailaddress`, `givenname`, `surname`) and `Name ID` (`user.userprincipalname`) match `samlSSO`'s **`Entra_id`** preset out of the box.
   * *(Optional — Groups for JIT Rules):* Click **+ Add a group claim** -> **Groups assigned to the application**. Note that Entra emits **Group Object IDs (UUIDs)** in `http://schemas.microsoft.com/ws/2008/06/identity/claims/groups` unless `sAMAccountName` / Cloud display names are selected — match that UUID in **Administration > Rules > JIT import rules**.
6. In **Section 3 — SAML Certificates**, download **Certificate (Base64)** and open it in a text editor.
7. In **Section 4 — Set up GLPI**, copy **Microsoft Entra Identifier**, **Login URL**, and **Logout URL**, and assign users/groups under **Users and groups**.

### Step B: Exact `samlSSO` Configuration in GLPI (Standard Profile)

| Tab | Setting | Value to Configure |
| :--- | :--- | :--- |
| **General** | `FRIENDLY NAME` / `IS ACTIVE` / `DEBUG` | `Microsoft Entra ID` / `On` / `Off` *(after testing)* |
| **General** | `LOGIN ICON` | `fa-brands fa-microsoft` |
| **Transit** | `COMPRESS REQUESTS` / `COMPRESS RESPONSES` | `On` / `On` |
| **Transit** | `REQUESTS PROXIED` | `On` if behind Nginx/Traefik/haproxy SSL offload; `Off` if Apache terminates HTTPS directly |
| **Transit** | `LOWER CASE ENCODING` / `VALIDATE XML` / `RELAX DEST VALIDATION` | `On` / `On` / `Off` |
| **Service provider** | `NAMEID FORMAT` | `Email Address` |
| **Service provider** | `SP CERTIFICATE` & `SP PRIVATE KEY` | Generated via **Generate Keypair** (`Database` or external `file`/`env`) |
| **Identity provider** | `ENTITY ID` | `https://sts.windows.net/<your-tenant-uuid>/` *(keep trailing `/`)* |
| **Identity provider** | `SSO URL` | `https://login.microsoftonline.com/<your-tenant-uuid>/saml2` |
| **Identity provider** | `SLO URL` | `https://login.microsoftonline.com/<your-tenant-uuid>/saml2` *(or leave blank to avoid logging users out of all Microsoft 365 tabs)* |
| **Identity provider** | `REQ AUTHN CONTEXT` | **`none`** *(critical — avoids `AADSTS75011` on Windows Hello / FIDO2 / passwordless MFA)* |
| **Identity provider** | `X509 CERTIFICATE` | Paste Entra's **Certificate (Base64)** PEM block |
| **Security** | `STRICT` / `JIT USER CREATION` / `SYNC ON LOGIN` | `On` / `On` / `On` *(optional)* |
| **Security (Inbound)** | `REQUIRE SIGNED MESSAGES` | **`Off`** *(unless you changed Entra Signing Option to "Sign SAML response and assertion")* |
| **Security (Inbound)** | `REQUIRE SIGNED ASSERTIONS` | **`On`** |
| **Security (Inbound)** | `REQUIRE ENCRYPTED ASSERTIONS` | **`Off`** *(see High-Security variant below)* |
| **Security (Inbound)** | `REQUIRE NAMEID` | **`On`** |
| **Security (Outbound)** | All Outbound Signing / Encryption toggles | `Off` *(see High-Security variant below)* |
| **Claim Mapping** | **Mapping Tools -> Apply Preset** | **`Entra_id`** |

### Optional: High-Security Entra Profile (Signed Requests + Encrypted Assertions)
If your security team requires signed `AuthnRequest` redirects and encrypted SAML assertions:
1. Copy GLPI's **Service provider > SP CERTIFICATE** into a local file named `glpi-sp.cer`.
2. **Request Signature Verification in Entra:** In **Section 3 (SAML Certificates)** -> **Verification certificates (optional)** -> click **Edit**, check **Require verification certificates**, upload `glpi-sp.cer`, and save. Then enable **Security > SIGN AUTHN REQUEST = `On`** in GLPI.
3. **Token Encryption in Entra** *(requires Entra ID P1/P2)*: In the left sidebar of the Enterprise App, open **Token encryption** -> **Import Certificate**, upload `glpi-sp.cer`, click the `...` menu -> **Activate token encryption certificate**. Then enable **Security > REQUIRE ENCRYPTED ASSERTIONS = `On`** in GLPI.

---

## 2. Okta

### Step A: Configure SAML 2.0 App Integration in Okta
1. In the Okta Admin Console, go to **Applications > Applications > Create App Integration** -> select **SAML 2.0** -> click **Next**.
2. Set **App name** to `GLPI` and click **Next**.
3. Under **Configure SAML -> General**:
   * **Single sign-on URL:** `https://glpi.example.com/plugins/samlsso/front/acs/1` *(keep **"Use this for Recipient URL and Destination URL"** checked)*
   * **Audience URI (SP Entity ID):** `https://glpi.example.com/` *(include the trailing `/`!)*
   * **Default RelayState:** **Leave blank!** *(`samlSSO` uses `RelayState` strictly for its own `$flowToken`; setting a static Default RelayState in Okta will break SP-initiated logins.)*
   * **Name ID format:** `EmailAddress`
   * **Application username:** `Email` *(or `Okta username`)*
4. Under **Attribute Statements (optional)**, add exact case-sensitive names matching `samlSSO`'s **`Okta`** preset:
   * `email` -> `user.email`
   * `firstName` -> `user.firstName`
   * `lastName` -> `user.lastName`
   * `primaryPhone` -> `user.primaryPhone` *(optional)*
   * `mobilePhone` -> `user.mobilePhone` *(optional)*
   * `title` -> `user.title` *(optional)*
5. Under **Group Attribute Statements (optional)**:
   * **Name:** `groups` | **Filter:** `Matches regex` -> `.*`
6. Click **Next** -> **Finish**. Open the **Sign On** tab -> **View SAML setup instructions** (or **Metadata details**) to copy the **Identity Provider Single Sign-On URL**, **Identity Provider Issuer**, and **X.509 Certificate**, then assign users/groups on the **Assignments** tab.

### Step B: Exact `samlSSO` Configuration in GLPI

| Tab | Setting | Value to Configure |
| :--- | :--- | :--- |
| **General** | `FRIENDLY NAME` / `IS ACTIVE` / `DEBUG` | `Okta` / `On` / `Off` |
| **Transit** | `REQUESTS PROXIED` / `VALIDATE XML` | `On` *(if behind reverse proxy)* / `On` |
| **Service provider** | `NAMEID FORMAT` | `Email Address` |
| **Identity provider** | `ENTITY ID` | `http://www.okta.com/<your-okta-app-id>` *(**Keep `http://`!** Do NOT change to `https://` — Okta's Issuer URI literally starts with `http://`)* |
| **Identity provider** | `SSO URL` | `https://<your-org>.okta.com/app/<app-name>/<app-id>/sso/saml` |
| **Identity provider** | `SLO URL` | Optional *(if enabling Single Logout under Okta's Advanced SAML Settings, also upload GLPI's `SP CERTIFICATE` there and enable `SIGN LOGOUT REQUEST = On` in GLPI)* |
| **Identity provider** | `REQ AUTHN CONTEXT` | **`none`** *(avoids auth-context mismatches with Okta FastPass / WebAuthn)* |
| **Identity provider** | `X509 CERTIFICATE` | Paste Okta's PEM X.509 Certificate |
| **Security** | `STRICT` / `JIT USER CREATION` | `On` / `On` |
| **Security (Inbound)** | `REQUIRE SIGNED MESSAGES` / `REQUIRE SIGNED ASSERTIONS` / `REQUIRE NAMEID` | `Off` / **`On`** / **`On`** *(Okta signs `<Assertion>` by default; if you set Okta's "Response" dropdown to "Signed" as well, you may also enable `REQUIRE SIGNED MESSAGES`)* |
| **Claim Mapping** | **Mapping Tools -> Apply Preset** | **`Okta`** |

---

## 3. Google Workspace

### Step A: Configure Custom SAML App in Google Admin Console
1. Sign in to [admin.google.com](https://admin.google.com) -> **Apps > Web and mobile apps** -> **Add app > Add custom SAML app**.
2. Name the app `GLPI` and click **Continue**.
3. On **Step 2 — Google Identity Provider details**, copy the **SSO URL**, **Entity ID**, and **Certificate** (click the copy/download icon), then click **Continue**.
4. On **Step 3 — Service provider details**:
   * **ACS URL:** `https://glpi.example.com/plugins/samlsso/front/acs/1`
   * **Entity ID:** `https://glpi.example.com/` *(include the trailing `/`!)*
   * **Start URL:** **Leave blank!** *(Google sends `Start URL` inside SAML `RelayState`, which overwrites SP-initiated `RelayState` tokens. Leave it blank — clicking the GLPI icon in Google's App Launcher still works automatically via `samlSSO`'s Double-Pass Solicited Flow!)*
   * **Signed response:** **Leave UNCHECKED** *(recommended — see warning below!)*
   * **Name ID format:** `EMAIL` | **Name ID:** `Basic Information > Primary email`
5. On **Step 4 — Attribute mapping**, click **Add mapping**:
   * `Basic Information > Primary email` -> App attribute: `email`
   * `Basic Information > First name` -> App attribute: `firstName`
   * `Basic Information > Last name` -> App attribute: `lastName`
   * *(Optional)* `Google groups` -> select relevant groups -> App attribute: `groups`
6. Click **Finish**, then click **User access** and turn the service **ON for everyone** (or selected Organizational Units).

> [!WARNING]
> **Google Workspace `"Signed response"` Checkbox Trap:**
> * When **Signed response is UNCHECKED** *(Google default)*, Google signs the inner `<saml:Assertion>` -> set **`REQUIRE SIGNED ASSERTIONS = On`** and **`REQUIRE SIGNED MESSAGES = Off`**.
> * When **Signed response is CHECKED**, Google signs **only** the outer `<samlp:Response>` and leaves the inner `<saml:Assertion>` **unsigned**! If you check *"Signed response"* in Google while leaving `REQUIRE SIGNED ASSERTIONS = On` in GLPI, login will fail with `The Assertion of the Response is not signed and the SP require it`!

### Step B: Exact `samlSSO` Configuration in GLPI

| Tab | Setting | Value to Configure |
| :--- | :--- | :--- |
| **General** | `FRIENDLY NAME` / `LOGIN ICON` / `IS ACTIVE` | `Google` / `fa-brands fa-google` / `On` |
| **Transit** | `REQUESTS PROXIED` / `VALIDATE XML` | `On` *(if behind reverse proxy)* / `On` |
| **Service provider** | `NAMEID FORMAT` | `Email Address` |
| **Identity provider** | `ENTITY ID` | `https://accounts.google.com/o/saml2?idpid=<your-google-idpid>` |
| **Identity provider** | `SSO URL` | `https://accounts.google.com/o/saml2/idp?idpid=<your-google-idpid>` |
| **Identity provider** | `SLO URL` | *(Leave blank — Google Workspace Custom SAML Apps do not expose a SAML SLO endpoint)* |
| **Identity provider** | `REQ AUTHN CONTEXT` | **`none`** |
| **Identity provider** | `X509 CERTIFICATE` | Paste Google's X.509 PEM Certificate |
| **Security** | `STRICT` / `JIT USER CREATION` | `On` / `On` |
| **Security (Inbound)** | `REQUIRE SIGNED MESSAGES` / `REQUIRE SIGNED ASSERTIONS` / `REQUIRE NAMEID` | **`Off`** / **`On`** / **`On`** *(assuming "Signed response" is unchecked in Google)* |
| **Claim Mapping** | **Mapping Tools -> Apply Preset** | **`Keycloak`** *(maps `email`, `firstName`, `lastName`, `groups` cleanly; delete unused phone/address rows if desired)* |

---

## 4. Microsoft Active Directory Federation Services (ADFS)

### Step A: Configure Relying Party Trust & Claim Rules in ADFS Management
1. Open **AD FS Management** on your Windows Server -> right-click **Relying Party Trusts** -> **Add Relying Party Trust** -> **Claims aware**.
2. Choose **Enter data about the relying party manually** *(or temporarily enable `DEBUG = On` in GLPI to import `https://glpi.example.com/plugins/samlsso/front/meta/1`, then turn `DEBUG` back `Off`)*:
   * **Display name:** `GLPI`
   * **Configure URL:** Check **Enable support for the SAML 2.0 WebSSO protocol** and set **Relying party SAML 2.0 SSO service URL** to:
     `https://glpi.example.com/plugins/samlsso/front/acs/1`
   * **Relying party trust identifier:** Add `https://glpi.example.com/` *(include the trailing `/`!)*
   * *(Optional — Single Logout):* After finishing the wizard, open the Relying Party Trust **Properties -> Endpoints -> Add SAML** -> Endpoint type: `SAML Logout`, Binding: `Redirect`, Trusted URL: `https://glpi.example.com/plugins/samlsso/front/logout/1`.
   * *(Optional — Signed Requests):* If you enable **SIGN AUTHN REQUEST** or **SIGN LOGOUT REQUEST** in GLPI, import GLPI's `SP CERTIFICATE` under **Properties -> Signature -> Add**, and ensure **Properties -> Advanced -> Secure hash algorithm** is set to **`SHA-256`**.
3. Right-click the `GLPI` Relying Party Trust -> **Edit Claim Issuance Policy** and add two rules:
   * **Rule 1 (`Send LDAP Attributes as Claims`):** Attribute store = `Active Directory`:
     * `E-Mail-Addresses` -> `E-Mail Address`
     * `Given-Name` -> `Given Name`
     * `Surname` -> `Surname`
     * `Telephone-Number` -> `Primary SID` *(or map `Telephone-Number` to outgoing claim URI `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/telephonenumber`)*
     * `Token-Groups - Unqualified Names` -> `Group` *(emits `http://schemas.xmlsoap.org/claims/Group` — or map to `http://schemas.microsoft.com/ws/2008/06/identity/claims/groups` to match the `Entra_id` preset directly)*
   * **Rule 2 (`Transform an Incoming Claim`):**
     * Incoming claim type: `E-Mail Address`
     * Outgoing claim type: `Name ID`
     * Outgoing name ID format: **`Email`** (Pass through all claim values).
4. Export ADFS's **Token-signing** certificate (`AD FS > Service > Certificates` -> right-click **Token-signing** -> **View Certificate > Details > Copy to File** -> **Base-64 encoded X.509 (.CER)**).

### Step B: Exact `samlSSO` Configuration in GLPI

| Tab | Setting | Value to Configure |
| :--- | :--- | :--- |
| **General** | `FRIENDLY NAME` / `LOGIN ICON` / `IS ACTIVE` | `ADFS` / `fa-brands fa-microsoft` / `On` |
| **Transit** | `LOWER CASE ENCODING` | **`On`** *(critical for ADFS `HTTP-Redirect` signature verification)* |
| **Transit** | `REQUESTS PROXIED` / `VALIDATE XML` | `On` *(if behind reverse proxy)* / `On` |
| **Service provider** | `NAMEID FORMAT` | `Email Address` |
| **Identity provider** | `ENTITY ID` | `http://<adfs-fqdn>/adfs/services/trust` *(**Keep `http://`!** ADFS's default Federation Service Identifier starts with `http://` — verify under `AD FS > Edit Federation Service Properties`)* |
| **Identity provider** | `SSO URL` | `https://<adfs-fqdn>/adfs/ls/` *(keep trailing `/`)* |
| **Identity provider** | `SLO URL` | `https://<adfs-fqdn>/adfs/ls/` *(Note: ADFS requires signed `LogoutRequest` messages by default — if configuring SLO, upload GLPI's `SP CERTIFICATE` to ADFS's **Signature** tab and enable `SIGN LOGOUT REQUEST = On` in GLPI!)* |
| **Identity provider** | `REQ AUTHN CONTEXT` | **`none`** *(critical — domain-joined browsers authenticating via Windows Integrated Authentication / Kerberos emit `urn:federation:authentication:windows`, which ADFS rejects if GLPI forces `PasswordProtectedTransport`!)* |
| **Identity provider** | `X509 CERTIFICATE` | Paste ADFS's Base-64 **Token-signing** certificate |
| **Security** | `STRICT` / `JIT USER CREATION` | `On` / `On` |
| **Security (Inbound)** | `REQUIRE SIGNED MESSAGES` / `REQUIRE SIGNED ASSERTIONS` / `REQUIRE NAMEID` | **`Off`** / **`On`** / **`On`** |
| **Security (Outbound)** | `SIGN LOGOUT REQUEST` | `On` *(if using ADFS Single Logout; requires `SP CERTIFICATE` added on ADFS Signature tab)* |
| **Claim Mapping** | **Mapping Tools -> Apply Preset** | **`Entra_id`** *(ADFS uses the same WS-Federation claim URIs; if you used ADFS's `Group` rule, set the `groups` row claim to `http://schemas.xmlsoap.org/claims/Group`)* |
