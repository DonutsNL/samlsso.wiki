# Configure samlSSO with Keycloak

> [!NOTE]
> These instructions were compiled from community deployments and verified Keycloak issue reports. If a newer Keycloak version changes a menu label, please open an issue on [GitHub](https://github.com/DonutsNL/samlsso/issues) so we can keep this guide sharp.

This guide walks through configuring **Keycloak** as a SAML 2.0 Identity Provider for `samlSSO` in GLPI — including fixing Keycloak's default **duplicate SAML attribute** behavior and providing an exact tab-by-tab GLPI blueprint.

*(See also: [Entra ID, Okta, Google & ADFS](Configure-Entra-ID-and-Okta), [Ping, Authentik, OneLogin & JumpCloud](Configure-Ping-Authentik-OneLogin-and-JumpCloud), and [`onelogin/php-saml` & Certificate Dependencies](PhpSaml-Configuration-and-Dependencies).)*

---

## Overview

The setup takes four steps:
1. **Create the IdP Profile in GLPI** — Get your unique SP URLs (`Entity ID`, `AcsUrl`, `SloUrl`) and generate an SP keypair.
2. **Create the SAML Client in Keycloak** — Register GLPI's endpoints and signing settings.
3. **Deduplicate Keycloak Attribute Mappers** — Prevent Keycloak from emitting duplicate `<saml:Attribute>` tags that `onelogin/php-saml` rejects as an attribute-injection risk.
4. **Finalize `samlSSO` in GLPI** — Copy Keycloak's metadata details into GLPI and apply the **Keycloak** claim preset.

---

## Part 1: Create the IdP Profile in `samlSSO` (GLPI)

1. In GLPI, verify **Setup > General > General setup > URL of the application** is set to your external HTTPS URL (e.g., `https://glpi.example.com`).
2. Navigate to **Setup > Plugins > samlSSO** and click **+ Add**.
3. Set **FRIENDLY NAME** to `Keycloak` and click **Add**.
4. Open your new **Keycloak** configuration and switch to the **Service provider** tab:
   * Click **Generate Keypair** (`RSA`, `2048` or `4096` bits, `SHA-256`) to replace the default example certificate, and click **Save**.
   * Use the **Copy to clipboard** buttons to copy your:
     * **Entity ID:** `https://glpi.example.com/` *(keep the trailing slash `/`!)*
     * **AcsUrl:** `https://glpi.example.com/plugins/samlsso/front/acs/1`
     * **SloUrl:** `https://glpi.example.com/plugins/samlsso/front/logout/1`
   * *Security tip:* Configure Keycloak manually using these copied values rather than leaving `DEBUG` enabled just to expose `MetaUrl`.

---

## Part 2: Configure the Keycloak Client

Log in to your Keycloak Admin Console and select your target Realm.

### 1. Create Client
1. Go to **Clients** -> **Create client**.
2. On **General Settings**:
   * **Client type:** `SAML`
   * **Client ID:** Paste your exact **Entity ID** from Part 1 (`https://glpi.example.com/` — **including the trailing slash `/`**).
   * **Name:** `GLPI`
3. Click **Next**.

### 2. Login & Endpoint Settings
On the client's **Settings** tab:
* **Home URL:** `https://glpi.example.com/?samlIdpId=1` *(replace `1` with your IdP row ID — allows Keycloak Account Console links to start cleanly at GLPI)*
* **Valid redirect URIs:** Paste your **AcsUrl** (`https://glpi.example.com/plugins/samlsso/front/acs/1`)
* **Master SAML Processing URL:** Paste your **AcsUrl** (`https://glpi.example.com/plugins/samlsso/front/acs/1`)
* *(Optional, under Fine Grain SAML Endpoint Configuration)*:
  * **Assertion Consumer Service POST Binding URL:** Your **AcsUrl** (`https://glpi.example.com/plugins/samlsso/front/acs/1`)
  * **Logout Service Redirect Binding URL:** Your **SloUrl** (`https://glpi.example.com/plugins/samlsso/front/logout/1`)

### 3. Signature, Encryption & NameID Settings
Scroll down on the **Settings** tab:
* **NameID format:** `email` *(or `username`, depending on how you identify GLPI users)*
* **Force POST binding:** `On` *(ensures assertions are delivered via `HTTP-POST`)*
* **Include AuthnStatement:** `On`
* **Sign documents:** `On`
* **Sign assertions:** `On`
* **Signature algorithm:** `RSA_SHA256`
* **Client signature required:** Set to `Off` for standard setup *(or set to `On` if you enable **SIGN AUTHN REQUEST** & **SIGN LOGOUT REQUEST** in GLPI — then open the client's **Keys > Signing keys config** tab in Keycloak and import GLPI's public **SP CERTIFICATE**)*.
* **Encrypt assertions:** Set to `Off` for standard setup *(or set to `On` if you enable **REQUIRE ENCRYPTED ASSERTIONS** in GLPI — then import GLPI's public **SP CERTIFICATE** under **Keys > Encryption keys config** in Keycloak)*.

Click **Save**.

---

## Part 3: Fix Duplicate Keycloak Attribute Mappers (Critical!)

Keycloak's default SAML `role_list` / `profile` client scopes frequently attach built-in mappers that emit **multiple `<saml:Attribute>` elements with the same `Name`** (for example, two `email` attributes). By default, `onelogin/php-saml` strictly rejects assertions containing duplicate attribute names (`Found an Attribute element with duplicated Name`) to prevent XML attribute-pollution attacks!

### 1. Configure Clean Dedicated Mappers
1. Open the **Client scopes** tab of your `GLPI` client.
2. Click the **`<client-id>-dedicated`** scope -> **Mappers** tab -> **Configure a new mapper** (or **Add mapper > By configuration**).
3. Add **User Property / User Attribute** mappers matching `samlSSO`'s built-in **Keycloak** preset (`SAML Attribute NameFormat: Basic`):
   * `email` -> User Attribute/Property `email` -> SAML Attribute Name `email`
   * `firstName` -> User Attribute/Property `firstName` -> SAML Attribute Name `firstName`
   * `lastName` -> User Attribute/Property `lastName` -> SAML Attribute Name `lastName`
   * *(Optional)* **Group list** mapper -> SAML Attribute Name `groups` (set **Single Group Attribute = `On`** so Keycloak sends one `<saml:Attribute Name="groups">` containing multiple `<saml:AttributeValue>` entries rather than duplicate `<saml:Attribute>` blocks!).

### 2. Remove Conflicting Default Scope Mappers
1. Return to your `GLPI` client's **Client scopes** tab.
2. Inspect assigned default scopes such as `profile` or `role_list`.
3. Either remove unneeded default scopes from this client, or delete conflicting mappers (`email`, `username`, `X500 surname`, etc.) so **only one `<saml:Attribute>` exists per attribute name** in the final XML response.

---

## Part 4: Finalize Configuration in GLPI (`samlSSO`)

### 1. Copy Keycloak Realm SAML Metadata
1. In Keycloak, go to **Realm settings** -> **General** tab.
2. Click **SAML 2.0 Identity Provider Metadata** to view the XML.
3. Copy these four values from the XML:
   * `entityID="..."` *(e.g., `https://keycloak.example.com/realms/myrealm` — note: **no** trailing slash)*
   * `<md:SingleSignOnService Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect" Location="..."/>`
   * `<md:SingleLogoutService Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect" Location="..."/>`
   * `<ds:X509Certificate>...</ds:X509Certificate>` (from `<md:KeyDescriptor use="signing">`)

### 2. Exact `samlSSO` Tab-by-Tab Configuration Blueprint

| Tab | Setting | Value to Configure |
| :--- | :--- | :--- |
| **General** | `FRIENDLY NAME` / `IS ACTIVE` / `DEBUG` | `Keycloak` / `On` / `Off` *(after testing)* |
| **Transit** | `COMPRESS REQUESTS` / `COMPRESS RESPONSES` | `On` / `On` |
| **Transit** | `REQUESTS PROXIED` | `On` if GLPI sits behind an SSL-offloading reverse proxy; `Off` otherwise |
| **Transit** | `VALIDATE XML` / `RELAX DEST VALIDATION` | `On` / `Off` |
| **Service provider** | `NAMEID FORMAT` | `Email Address` *(or `Unspecified` if Keycloak sends `username`)* |
| **Service provider** | `SP CERTIFICATE` & `SP PRIVATE KEY` | Generated via **Generate Keypair** |
| **Identity provider** | `ENTITY ID` | `https://keycloak.example.com/realms/myrealm` *(exact `entityID` from Realm Metadata)* |
| **Identity provider** | `SSO URL` | `https://keycloak.example.com/realms/myrealm/protocol/saml` |
| **Identity provider** | `SLO URL` | `https://keycloak.example.com/realms/myrealm/protocol/saml` |
| **Identity provider** | `REQ AUTHN CONTEXT` | **`none`** *(prevents errors when users authenticate via WebAuthn/passkeys or brokered IdPs)* |
| **Identity provider** | `X509 CERTIFICATE` | Paste `<ds:X509Certificate>` wrapped in `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` |
| **Security** | `STRICT` / `JIT USER CREATION` / `SYNC ON LOGIN` | `On` / `On` / `On` *(optional)* |
| **Security (Inbound)** | `REQUIRE SIGNED MESSAGES` | **`On`** *(since `Sign documents = On` in Part 2.3)* |
| **Security (Inbound)** | `REQUIRE SIGNED ASSERTIONS` | **`On`** *(since `Sign assertions = On` in Part 2.3)* |
| **Security (Inbound)** | `REQUIRE ENCRYPTED ASSERTIONS` | `Off` *(or `On` if `Encrypt assertions = On` + SP cert imported in Keycloak)* |
| **Security (Inbound)** | `REQUIRE NAMEID` | **`On`** |
| **Security (Outbound)** | `SIGN AUTHN REQUEST` / `SIGN LOGOUT REQUEST` | `Off` *(or `On` if `Client signature required = On` + SP cert imported in Keycloak)* |
| **Claim Mapping** | **Mapping Tools -> Apply Preset** | **`Keycloak`** |

Open an incognito browser window, visit your GLPI login page, and click **Keycloak** to verify the complete login flow!
