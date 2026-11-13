# Configure Ping Identity, Authentik, OneLogin & JumpCloud

This guide provides step-by-step IdP console configurations and exact tab-by-tab `samlSSO` settings for **Ping Identity (PingOne / PingFederate)**, **Authentik**, **OneLogin**, and **JumpCloud**.

*(See also: [Entra ID, Okta, Google Workspace & ADFS](Configure-Entra-ID-and-Okta), [Keycloak](Configure-Keycloak), [WatchGuard AuthPoint](Configure-Watchguard-AuthPoint), and [`onelogin/php-saml` & Certificate Dependencies](PhpSaml-Configuration-and-Dependencies).)*

---

## Pre-Flight Steps in GLPI (Applies to All Providers)

1. In GLPI, confirm **Setup > General > General setup > URL of the application** is set to your external HTTPS URL (e.g., `https://glpi.example.com`).
2. Navigate to **Setup > Plugins > samlSSO**, click **+ Add**, enter a **Friendly Name**, and click **Add**.
3. Open your new configuration (row ID `1` in the examples below), go to the **Service provider** tab, click **Generate Keypair** (`RSA`, `2048` or `4096` bits, `SHA-256`), and click **Save**.
4. Copy your exact read-only SP values from the **Service provider** tab:
   * **Entity ID:** `https://glpi.example.com/` *(always keep the trailing slash `/`!)*
   * **AcsUrl:** `https://glpi.example.com/plugins/samlsso/front/acs/1`
   * **SloUrl:** `https://glpi.example.com/plugins/samlsso/front/logout/1`

---

## 1. Ping Identity (PingOne & PingFederate)

### Step A: Configure SAML Application in PingOne / PingFederate
1. **In PingOne** (*Applications > Applications > + Add Application > SAML Application > Manually Enter*):
   * **ACS URLs:** `https://glpi.example.com/plugins/samlsso/front/acs/1`
   * **Entity ID:** `https://glpi.example.com/` *(include the trailing `/`!)*
   * **SLO Endpoint (Optional):** `https://glpi.example.com/plugins/samlsso/front/logout/1` (`HTTP Redirect` binding)
   * **Assertion Validity Duration:** `300` seconds
   * **Sign Assertion & Response:** Select **Sign Assertion** *(or **Sign Response & Assertion**)* with `RSA_SHA256`.
   * *(Important — Encryption in PingFederate / PingOne):* If enabling encryption, choose **Whole Assertion Encryption** (`<saml:EncryptedAssertion>`), **never** per-attribute encryption (`<saml:EncryptedAttribute>` is rejected by `onelogin/php-saml`). Upload GLPI's `SP CERTIFICATE` if encrypting assertions or verifying signed `AuthnRequest` messages.
2. **Attribute Mappings:**
   * `saml_subject` (`NameID`) -> `Email Address` (`urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress`)
   * `email` -> `Email Address`
   * `firstName` -> `Given Name`
   * `lastName` -> `Family Name`
   * `groups` -> `Group Names` *(multi-valued)*
3. Open the **Configuration** tab of your Ping application and copy the **Issuer ID**, **Single SignOn Service** (`HTTP-Redirect` URL), **Single Logout Service**, and download the **Signing Certificate** (X.509 PEM). Enable the application toggle.

### Step B: Exact `samlSSO` Configuration in GLPI

| Tab | Setting | Value to Configure |
| :--- | :--- | :--- |
| **General** | `FRIENDLY NAME` / `IS ACTIVE` / `DEBUG` | `PingOne` / `On` / `Off` |
| **Transit** | `REQUESTS PROXIED` / `VALIDATE XML` | `On` *(if behind reverse proxy)* / `On` |
| **Service provider** | `NAMEID FORMAT` | `Email Address` |
| **Identity provider** | `ENTITY ID` | Paste Ping **Issuer ID** verbatim *(e.g., `https://auth.pingone.eu/<env-id>`)* |
| **Identity provider** | `SSO URL` | Paste Ping **Single SignOn Service** (`HTTP-Redirect`) URL |
| **Identity provider** | `SLO URL` | Paste Ping **Single Logout Service** URL *(optional)* |
| **Identity provider** | `REQ AUTHN CONTEXT` | **`none`** |
| **Identity provider** | `X509 CERTIFICATE` | Paste Ping's X.509 PEM Signing Certificate |
| **Security** | `STRICT` / `JIT USER CREATION` | `On` / `On` |
| **Security (Inbound)** | `REQUIRE SIGNED MESSAGES` / `REQUIRE SIGNED ASSERTIONS` / `REQUIRE NAMEID` | **`Off`** *(or `On` if "Sign Response & Assertion" was chosen)* / **`On`** / **`On`** |
| **Claim Mapping** | **Mapping Tools -> Apply Preset** | **`Keycloak`** *(matches `email`, `firstName`, `lastName`, `groups`)* |

---

## 2. Authentik

Authentik is widely used alongside containerized GLPI deployments. Pay special attention to **Step A.2 (Signing Certificate)** below — by default, a new Authentik SAML Provider leaves its signing certificate unset, which causes `php-saml` to reject the unsigned assertion!

### Step A: Configure SAML Provider & Application in Authentik
1. Sign in to the **Authentik Admin Interface** -> **Applications > Providers** -> **Create** -> **SAML Provider**:
   * **Name:** `GLPI SAML Provider`
   * **Authentication flow / Authorization flow:** Select your standard authentication & explicit/implicit authorization flows.
   * **Protocol settings:**
     * **ACS URL:** `https://glpi.example.com/plugins/samlsso/front/acs/1`
     * **Issuer:** `https://auth.example.com` *(this becomes GLPI's **Identity provider > ENTITY ID** — remember the exact string!)*
     * **Service Provider Binding:** **`Post`** *(critical — `php-saml` requires `HTTP-POST` at `/front/acs/{id}`!)*
     * **Audience:** `https://glpi.example.com/` *(include the trailing `/`!)*
2. **Advanced protocol settings (Critical!):**
   * **Signing Certificate:** Select an active keypair (e.g., `authentik Self-signed Certificate`), and check **Sign assertions**! *(Without a Signing Certificate selected here, Authentik emits completely unsigned SAML responses.)*
   * **Verification Certificate:** Leave empty unless you also enable **Security > SIGN AUTHN REQUEST = On** in GLPI *(if you do, import GLPI's `SP CERTIFICATE` under **System > Certificates** in Authentik first and select it here)*.
   * **Property mappings:** Select Authentik's built-in SAML mappings (`authentik default SAML Mapping: Email`, `Name` / `Username`, `Groups` — note these emit standard WS-Federation URIs matching `samlSSO`'s **`Entra_id`** preset, except `Groups` which emits `http://schemas.xmlsoap.org/claims/Group`!), and set **NameID Property Mapping** to `authentik default SAML Mapping: Email`.
   * **Digest algorithm / Signature algorithm:** `SHA256` / `RSA-SHA256`.
3. Go to **Applications > Applications** -> **Create**:
   * **Name:** `GLPI` | **Slug:** `glpi`
   * **Provider:** `GLPI SAML Provider`
   * **Launch URL:** `https://glpi.example.com/?samlIdpId=1` *(makes clicking the GLPI tile on Authentik's user dashboard initiate a clean solicited login!)*
4. Open **Applications > Providers > GLPI SAML Provider** -> **Metadata** tab to copy the **SSO URL (`Redirect`)**, **SLO URL (`Redirect`)**, and download the **Signing Certificate**.

### Step B: Exact `samlSSO` Configuration in GLPI

| Tab | Setting | Value to Configure |
| :--- | :--- | :--- |
| **General** | `FRIENDLY NAME` / `IS ACTIVE` / `DEBUG` | `Authentik` / `On` / `Off` |
| **Transit** | `REQUESTS PROXIED` / `VALIDATE XML` | `On` *(if GLPI is behind Traefik/Nginx/Caddy)* / `On` |
| **Service provider** | `NAMEID FORMAT` | `Email Address` |
| **Identity provider** | `ENTITY ID` | Exact **Issuer** configured in Authentik *(e.g., `https://auth.example.com`)* |
| **Identity provider** | `SSO URL` | `https://auth.example.com/application/saml/glpi/sso/binding/redirect/` |
| **Identity provider** | `SLO URL` | `https://auth.example.com/application/saml/glpi/slo/binding/redirect/` *(optional)* |
| **Identity provider** | `REQ AUTHN CONTEXT` | **`none`** *(important when Authentik flows use WebAuthn / passkeys / TOTP stages)* |
| **Identity provider** | `X509 CERTIFICATE` | Paste the PEM certificate selected as Authentik's **Signing Certificate** |
| **Security** | `STRICT` / `JIT USER CREATION` | `On` / `On` |
| **Security (Inbound)** | `REQUIRE SIGNED MESSAGES` / `REQUIRE SIGNED ASSERTIONS` / `REQUIRE NAMEID` | **`Off`** *(or `On` if "Sign responses" is also checked in Authentik)* / **`On`** / **`On`** |
| **Claim Mapping** | **Mapping Tools -> Apply Preset** | Apply **`Entra_id`**, then update `firstname` -> `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name` (or create custom Authentik SAML Property Mappings for `firstName`/`lastName`) and `groups` -> `http://schemas.xmlsoap.org/claims/Group` *(or sign in once and pick directly from the `✅ Observed` dropdown!)* |

---

## 3. OneLogin

### Step A: Configure Custom SAML Test Connector in OneLogin
1. In the **OneLogin Admin Portal**, go to **Applications > Applications > Add App**, search for **`SAML Custom Connector (Advanced)`**, name it `GLPI`, and click **Save**.
2. Open the **Configuration** tab:
   * **Audience (EntityID):** `https://glpi.example.com/` *(include the trailing `/`!)*
   * **Recipient:** `https://glpi.example.com/plugins/samlsso/front/acs/1`
   * **ACS (Consumer) URL Validator:** `^https:\/\/glpi\.example\.com\/plugins\/samlsso\/front\/acs\/1$` *(escape dots and slashes as a valid regex!)*
   * **ACS (Consumer) URL:** `https://glpi.example.com/plugins/samlsso/front/acs/1`
   * **Single Logout URL:** `https://glpi.example.com/plugins/samlsso/front/logout/1`
   * **Login URL:** `https://glpi.example.com/?samlIdpId=1` & set **SAML Initiator** to **`Service Provider`**!
   * **SAML nameID format:** `Email`
   * **SAML signature element:** **`Assertion`** *(or `Both`)*
3. Open the **Parameters** tab and click **`+`** to add SAML custom parameters *(check **"Include in SAML assertion"** on each!)*:
   * `email` -> `Email`
   * `firstName` -> `First Name`
   * `lastName` -> `Last Name`
   * `groups` -> `User Roles` *(or `MemberOf`, semicolon-delimited / multi-value)*
4. Open the **SSO** tab:
   * Set **SAML Signature Algorithm** to **`SHA-256`**.
   * Copy **Issuer URL**, **SAML 2.0 Endpoint (HTTP)**, **SLO Endpoint (HTTP)**, and click **View Details** on the X.509 Certificate to copy the **X.509 PEM** block.

### Step B: Exact `samlSSO` Configuration in GLPI

| Tab | Setting | Value to Configure |
| :--- | :--- | :--- |
| **General** | `FRIENDLY NAME` / `IS ACTIVE` / `DEBUG` | `OneLogin` / `On` / `Off` |
| **Transit** | `REQUESTS PROXIED` / `VALIDATE XML` | `On` *(if behind reverse proxy)* / `On` |
| **Service provider** | `NAMEID FORMAT` | `Email Address` |
| **Identity provider** | `ENTITY ID` | `https://app.onelogin.com/saml/metadata/<connector-id>` |
| **Identity provider** | `SSO URL` | `https://<subdomain>.onelogin.com/trust/saml2/http-redirect/sso/<connector-id>` *(use the `http-redirect` URL, or standard `http-post` SSO endpoint if OneLogin routes both)* |
| **Identity provider** | `SLO URL` | `https://<subdomain>.onelogin.com/trust/saml2/http-redirect/slo/<connector-id>` |
| **Identity provider** | `REQ AUTHN CONTEXT` | **`none`** |
| **Identity provider** | `X509 CERTIFICATE` | Paste OneLogin's X.509 PEM Certificate |
| **Security** | `STRICT` / `JIT USER CREATION` | `On` / `On` |
| **Security (Inbound)** | `REQUIRE SIGNED MESSAGES` / `REQUIRE SIGNED ASSERTIONS` / `REQUIRE NAMEID` | **`Off`** / **`On`** / **`On`** |
| **Claim Mapping** | **Mapping Tools -> Apply Preset** | **`Keycloak`** *(matches `email`, `firstName`, `lastName`, `groups`)* |

---

## 4. JumpCloud

### Step A: Configure Custom SAML App in JumpCloud
1. In the **JumpCloud Admin Portal**, go to **User Authentication > SSO Applications** -> **+ Add New Application** -> **Custom Application** -> select **Manage Single Sign-On (SSO)** -> **Configure SSO with SAML**.
2. On the **SSO** tab:
   * **IdP Entity ID:** `https://console.jumpcloud.com/glpi` *(choose any unique URI and paste the exact same URI into GLPI's `Identity provider > ENTITY ID`)*
   * **SP Entity ID:** `https://glpi.example.com/` *(include the trailing `/`!)*
   * **ACS URLs:** `https://glpi.example.com/plugins/samlsso/front/acs/1`
   * **SAMLSubject NameID:** `email`
   * **SAMLSubject NameID Format:** `urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress`
   * **Signature Algorithm:** `RSA-SHA256`
   * **Sign:** **`Assertion`** *(JumpCloud default)*
   * **Login URL:** `https://glpi.example.com/?samlIdpId=1`
   * **Default RelayState:** **Leave blank!**
3. Under **Attributes**, add:
   * `email` -> `email`
   * `firstName` -> `firstname`
   * `lastName` -> `lastname`
   * Under **Group Attributes**, check **include group attribute** and set its name to `groups`.
4. Save the application, download the **JumpCloud Certificate** from the SSO menu, copy the **IDP URL**, and assign User Groups on the **User Groups** tab.

### Step B: Exact `samlSSO` Configuration in GLPI

| Tab | Setting | Value to Configure |
| :--- | :--- | :--- |
| **General** | `FRIENDLY NAME` / `IS ACTIVE` / `DEBUG` | `JumpCloud` / `On` / `Off` |
| **Transit** | `REQUESTS PROXIED` / `VALIDATE XML` | `On` *(if behind reverse proxy)* / `On` |
| **Service provider** | `NAMEID FORMAT` | `Email Address` |
| **Identity provider** | `ENTITY ID` | `https://console.jumpcloud.com/glpi` *(exact `IdP Entity ID` chosen in Step A)* |
| **Identity provider** | `SSO URL` | `https://sso.jumpcloud.com/saml2/<your-app-url-suffix>` |
| **Identity provider** | `SLO URL` | *(Leave blank unless JumpCloud SLO is configured)* |
| **Identity provider** | `REQ AUTHN CONTEXT` | **`none`** |
| **Identity provider** | `X509 CERTIFICATE` | Paste JumpCloud's PEM Certificate |
| **Security** | `STRICT` / `JIT USER CREATION` | `On` / `On` |
| **Security (Inbound)** | `REQUIRE SIGNED MESSAGES` / `REQUIRE SIGNED ASSERTIONS` / `REQUIRE NAMEID` | **`Off`** / **`On`** / **`On`** |
| **Claim Mapping** | **Mapping Tools -> Apply Preset** | **`Keycloak`** *(matches `email`, `firstName`, `lastName`, `groups`)* |
