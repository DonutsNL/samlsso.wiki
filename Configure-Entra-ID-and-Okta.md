# Configure Microsoft Entra ID, Okta, Google Workspace & ADFS

This guide provides step-by-step instructions for integrating `samlSSO` with four widely deployed enterprise Identity Providers.

Before starting any guide below:
1. In GLPI, go to **Setup > General > General setup** and verify **URL of the application** is your external HTTPS URL (e.g., `https://glpi.example.com`).
2. Go to **Setup > Plugins > samlSSO**, click **+ Add**, enter a friendly **Name**, and click **Add**.
3. Open the newly created IdP configuration, go to the **Service provider** tab, click **Generate Keypair** to replace the default example certificate, click **Save**, and keep your **Entity ID**, **AcsUrl** (`/plugins/samlsso/front/acs/{id}`), and **SloUrl** (`/plugins/samlsso/front/logout/{id}`) handy.

---

## 1. Microsoft Entra ID (Azure AD)

### Step A: Create Enterprise Application in Entra Admin Center
1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) and navigate to **Identity > Applications > Enterprise applications**.
2. Click **+ New application** -> **+ Create your own application**.
3. Name it `GLPI`, select **Integrate any other application you don't find in the gallery (Non-gallery)**, and click **Create**.
4. Open **Single sign-on** in the left menu and select **SAML**.

### Step B: Basic SAML Configuration (Section 1)
Click **Edit** on **Basic SAML Configuration** and copy the exact values from `samlSSO`'s **Service provider** tab:
* **Identifier (Entity ID):** `https://glpi.example.com` *(your exact GLPI `Entity ID`)*
* **Reply URL (Assertion Consumer Service URL):** `https://glpi.example.com/plugins/samlsso/front/acs/1` *(replace `1` with your IdP's row ID)*
* **Sign on URL** *(Recommended for MyApps portal tiles)*: `https://glpi.example.com/?samlIdpId=1`
* **Logout URL (Optional):** `https://glpi.example.com/plugins/samlsso/front/logout/1`

Click **Save**.

### Step C: Attributes & Claims (Section 2)
By default, Entra ID emits standard WS-Federation claim URIs (`.../claims/emailaddress`, `.../claims/givenname`, `.../claims/surname`) and sets **Unique User Identifier (Name ID)** to `user.userprincipalname` (`emailAddress` format) — which matches `samlSSO`'s built-in **Entra_id** preset out of the box!

* **Optional — Emitting Group Claims for `JIT Import Rules`:**
  1. Click **Edit** on **Attributes & Claims** -> **+ Add a group claim**.
  2. Choose **Groups assigned to the application** (recommended on large tenants so Entra does not exceed the 150-group SAML token cap).
  3. Note that Entra SAML emits **Group Object IDs (UUIDs)** in `http://schemas.microsoft.com/ws/2008/06/identity/claims/groups` unless you select `sAMAccountName` / Cloud-only group display names. Use that Group Object ID in your GLPI `JIT import rules` criterion!

### Step D: Certificates & Verification (Section 3 & 4)
1. Under **SAML Certificates (Section 3)**, click **Download** next to **Certificate (Base64)**. Open the `.cer` file in a text editor — this is your **IdP X.509 Certificate**.
   *(Optional: if you enable **Sign AuthnRequests** in GLPI, click **Edit** on **Verification certificates (optional)** in Entra and upload GLPI's public **SP Certificate**.)*
2. Under **Set up GLPI (Section 4)**, copy:
   * **Microsoft Entra Identifier** -> paste into GLPI's **Identity provider > IdP Entity ID** (`https://sts.windows.net/<tenant-id>/`)
   * **Login URL** -> paste into **Single Sign-On Service URL** (`https://login.microsoftonline.com/<tenant-id>/saml2`)
   * **Logout URL** -> paste into **Single Logout Service URL**
3. Assign users/groups under **Users and groups** in Entra.

### Step E: Finalize in GLPI (`samlSSO`)
1. On the **Identity provider** tab:
   * Paste the **IdP Entity ID**, **SSO URL**, **SLO URL**, and **Base64 Certificate** (including `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----`).
   * **Important Entra Tip (`AADSTS75011`):** Under **Requested AuthnContext**, select **`none`**! Users signing into Entra via Windows Hello, FIDO2 passkeys, MFA passwordless, or federated IdPs do not match `PasswordProtectedTransport` and Entra will throw `AADSTS75011` if `PasswordProtectedTransport` is requested with `exact` comparison.
2. On the **Claim Mapping** tab, click **Mapping Tools -> Apply Preset -> Entra_id**.
3. On the **Security** tab, enable **Strict**, **Want Assertions Signed**, and (if desired) **User JIT** + **Sync on Login**.
4. On the **General** tab, choose `fa-brands fa-microsoft` as the icon, enable **Is active**, and click **Save**.

---

## 2. Okta

1. In the Okta Admin Console, go to **Applications > Applications > Create App Integration** and choose **SAML 2.0**.
2. Name the app `GLPI` and click **Next**.
3. Under **SAML Settings**:
   * **Single sign-on URL:** `https://glpi.example.com/plugins/samlsso/front/acs/1` *(keep "Use this for Recipient URL and Destination URL" checked)*
   * **Audience URI (SP Entity ID):** `https://glpi.example.com`
   * **Name ID format:** `EmailAddress`
   * **Application username:** `Email` *(or `Okta username`)*
4. Under **Attribute Statements (optional)**, add attribute names matching `samlSSO`'s **Okta** preset:
   * `email` -> `user.email`
   * `firstName` -> `user.firstName`
   * `lastName` -> `user.lastName`
   * `primaryPhone` -> `user.primaryPhone` *(optional)*
   * `mobilePhone` -> `user.mobilePhone` *(optional)*
   * `title` -> `user.title` *(optional)*
5. Under **Group Attribute Statements (optional)**:
   * **Name:** `groups` | **Filter:** `Matches regex` -> `.*`
6. Finish the wizard, open the **Sign On** tab in Okta, and copy the **Issuer (IdP Entity ID)**, **Sign-On URL**, and **X.509 Certificate** into GLPI's **Identity provider** tab.
7. In GLPI, apply the **Okta** preset under **Claim Mapping -> Mapping Tools**, assign users to the app in Okta, enable **Is active**, and click **Save**.

---

## 3. Google Workspace

1. Open the [Google Admin console](https://admin.google.com) and go to **Apps > Web and mobile apps > Add app > Add custom SAML app**.
2. Name the app `GLPI` and click **Continue**.
3. On **Google Identity Provider details**, copy:
   * **SSO URL** -> GLPI **Single Sign-On Service URL**
   * **Entity ID** -> GLPI **IdP Entity ID**
   * **Certificate** -> GLPI **IdP X.509 Certificate**
4. Click **Continue** to **Service provider details**:
   * **ACS URL:** `https://glpi.example.com/plugins/samlsso/front/acs/1`
   * **Entity ID:** `https://glpi.example.com`
   * **Start URL:** `https://glpi.example.com/?samlIdpId=1`
   * **Signed response:** Check `Signed response` (or leave default assertion signing and enable **Want Assertions Signed** in GLPI).
   * **Name ID format:** `EMAIL` | **Name ID:** `Basic Information > Primary email`
5. Under **Attribute mapping**, map:
   * `Primary email` -> `email`
   * `First name` -> `firstName`
   * `Last name` -> `lastName`
   *(In GLPI's **Claim Mapping** tab, you can apply the **Keycloak** or **Okta** preset since `email`, `firstName`, and `lastName` match cleanly!)*
6. Turn the app **ON for everyone** (or target organizational units) in Google Workspace, enable **Is active** in GLPI, and test!

---

## 4. Microsoft Active Directory Federation Services (ADFS)

ADFS has two classic SAML quirks that `samlSSO` supports natively:

1. **Enable `Lowercase URL Encoding` (`Transit` tab):** When GLPI signs outbound `HTTP-Redirect` `AuthnRequest` or `LogoutRequest` URLs, ADFS expects lowercase percent-encoding (`%2f` rather than `%2F`). Toggle **Lowercase URL Encoding = On** on the **Transit** tab!
2. **Temporarily Expose `MetaUrl` or Configure Relying Party Trust Manually:**
   * Either enable **Debug** temporarily on the **General** tab so ADFS can import `https://glpi.example.com/plugins/samlsso/front/meta/1` (remember to turn **Debug** back **Off** afterward!), **or** configure the Relying Party Trust manually:
     * **Relying party trust identifier:** `https://glpi.example.com`
     * **SAML 2.0 SSO service URL (`POST` binding):** `https://glpi.example.com/plugins/samlsso/front/acs/1`
     * **SAML Logout endpoint (`Redirect` binding):** `https://glpi.example.com/plugins/samlsso/front/logout/1`
3. **Issuance Transform Rules in ADFS:**
   * Rule 1 (**Send LDAP Attributes as Claims**): Map `E-Mail-Addresses -> E-Mail Address`, `Given-Name -> Given Name`, `Surname -> Surname`, and `Token-Groups - Unqualified Names -> Group`.
   * Rule 2 (**Transform an Incoming Claim**): Transform `E-Mail Address` -> Outgoing claim type **`Name ID`** with Outgoing name ID format **`Email`**.
4. Export ADFS's **Token-signing certificate** as **Base-64 encoded X.509 (.CER)** and paste it into GLPI's **Identity provider > IdP X.509 Certificate** alongside your ADFS Entity ID (`http://<adfs-fqdn>/adfs/services/trust`) and SSO URL (`https://<adfs-fqdn>/adfs/ls/`).
