# Configure samlSSO with WatchGuard AuthPoint

> [!NOTE]
> These instructions were compiled from WatchGuard AuthPoint documentation and community deployments. If WatchGuard Cloud updates a field label, please open an issue on [GitHub](https://github.com/DonutsNL/samlsso/issues).

This guide walks through configuring **WatchGuard AuthPoint** (WatchGuard Cloud) as a SAML 2.0 Identity Provider for `samlSSO` in GLPI.

---

## Overview

The configuration has four parts:
1. **Get Service Provider (SP) Endpoints from `samlSSO`** — Create the IdP profile in GLPI and copy your unique URLs.
2. **Create the SAML Resource in WatchGuard Cloud** — Register GLPI and configure SAML attributes.
3. **Finalize `samlSSO` in GLPI** — Copy AuthPoint's metadata into GLPI and map claims.
4. **Add an AuthPoint Authentication Policy** — Grant users access to the GLPI resource.

---

## Part 1: Get Service Provider (SP) Info from `samlSSO` (GLPI)

1. In GLPI, ensure **Setup > General > General setup > URL of the application** is set to your external HTTPS URL (e.g., `https://glpi.yourcompany.com`).
2. Navigate to **Setup > Plugins > samlSSO** and click **+ Add**.
3. Set **Name** to `WatchGuard AuthPoint` and click **Add**.
4. Open your new **WatchGuard AuthPoint** configuration (note its numeric **ID**, e.g. `1`) and switch to the **Service provider** tab:
   * Click **Generate Keypair** to replace the default example certificate and click **Save**.
   * Copy **Entity ID** (e.g., `https://glpi.yourcompany.com`).
   * Copy **AcsUrl** (e.g., `https://glpi.yourcompany.com/plugins/samlsso/front/acs/1`).
   * Copy **SloUrl** (e.g., `https://glpi.yourcompany.com/plugins/samlsso/front/logout/1`).

---

## Part 2: Configure the AuthPoint Resource (WatchGuard Cloud)

1. Sign in to **WatchGuard Cloud** and navigate to **Configure > AuthPoint > Resources**.
2. Click **Add Resource**, select **SAML** from the resource type dropdown, and fill in:
   * **Name:** `GLPI`
   * **Application Type:** Free / Custom SAML
   * **Service Provider Entity ID:** Paste your **Entity ID** from Part 1 (`https://glpi.yourcompany.com`)
   * **Assertion Consumer Service (ACS) URL:** Paste your **AcsUrl** from Part 1 (`https://glpi.yourcompany.com/plugins/samlsso/front/acs/1`)
   * **User ID:** Select `Email` (or `User Principal Name` / `sAMAccountName` — this becomes the SAML `NameId`, which `samlSSO` maps automatically to GLPI's `username`)
   * **Single Logout URL (Optional):** Paste your **SloUrl** from Part 1
3. Under **SAML Attributes**, click **Add Attribute** to expose profile fields for GLPI's **Claim Mapping** tab:
   * `email` -> `mail`
   * `firstName` -> `givenName`
   * `lastName` -> `sn`
   * *(Optional)* `phone` -> `telephoneNumber`
4. Click **Save**.

---

## Part 3: Finalize `samlSSO` Configuration (GLPI)

1. In WatchGuard AuthPoint's Resources list, click the three-dots menu next to your **GLPI** resource and download the **Metadata** XML file (or view certificate/URL details).
2. Open the downloaded XML file in a text editor and copy:
   * `entityID` *(e.g., `https://sp.authpoint.watchguard.com/...`)*
   * `SingleSignOnService` `Location` URL (`HTTP-Redirect` binding)
   * `SingleLogoutService` `Location` URL (if used)
   * `X509Certificate` block
3. Return to GLPI (**Setup > Plugins > samlSSO**), edit **WatchGuard AuthPoint**, and open the **Identity provider** tab:
   * **IdP Entity ID:** Paste `entityID`
   * **Single Sign-On Service URL:** Paste `SingleSignOnService` URL
   * **Single Logout Service URL:** Paste `SingleLogoutService` URL
   * **IdP X.509 Certificate:** Paste the certificate wrapped in `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` headers.
4. Open the **Claim Mapping** tab:
   * Click **Mapping Tools -> Apply Preset -> Keycloak** *(this pre-fills `email`, `firstName`, `lastName`, and `phone` matching the attributes created in Part 2; delete any unused optional rows)*.
5. Open the **Security** tab and enable **Strict**, **Want Assertions Signed**, and **User JIT** (if you want new users provisioned automatically).
6. Open the **General** tab, enable **Is active**, and click **Save**.

---

## Part 4: Add an AuthPoint Authentication Policy

1. In WatchGuard Cloud, navigate to **Configure > AuthPoint > Authentication Policies**.
2. Click **Add Policy** (or edit your existing SSO group policy).
3. Add the **GLPI** resource and select the user groups and authentication methods (Push, OTP, Password) required.
4. Click **Save**.

Open an incognito browser window, visit your GLPI login page, and click **WatchGuard AuthPoint** to test the sign-in!
