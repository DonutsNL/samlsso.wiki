# Configure samlSSO with WatchGuard AuthPoint

> [!NOTE]
> These instructions were compiled from WatchGuard AuthPoint documentation and community deployments. If WatchGuard Cloud updates a field label, please open an issue on [GitHub](https://github.com/DonutsNL/samlsso/issues).

This guide walks through configuring **WatchGuard AuthPoint** (WatchGuard Cloud) as a SAML 2.0 Identity Provider for `samlSSO` in GLPI, including an exact tab-by-tab GLPI configuration blueprint.

*(See also: [Entra ID, Okta, Google & ADFS](Configure-Entra-ID-and-Okta), [Keycloak](Configure-Keycloak), [Ping, Authentik, OneLogin & JumpCloud](Configure-Ping-Authentik-OneLogin-and-JumpCloud), and [`onelogin/php-saml` & Certificate Dependencies](PhpSaml-Configuration-and-Dependencies).)*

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
3. Set **FRIENDLY NAME** to `WatchGuard AuthPoint` and click **Add**.
4. Open your new **WatchGuard AuthPoint** configuration (note its numeric **ID**, e.g. `1`) and switch to the **Service provider** tab:
   * Click **Generate Keypair** to replace the default example certificate and click **Save**.
   * Copy **Entity ID** (`https://glpi.yourcompany.com/` — **keep the trailing slash `/`**!).
   * Copy **AcsUrl** (`https://glpi.yourcompany.com/plugins/samlsso/front/acs/1`).
   * Copy **SloUrl** (`https://glpi.yourcompany.com/plugins/samlsso/front/logout/1`).

---

## Part 2: Configure the AuthPoint Resource (WatchGuard Cloud)

1. Sign in to **WatchGuard Cloud** and navigate to **Configure > AuthPoint > Resources**.
2. Click **Add Resource**, select **SAML** from the resource type dropdown, and fill in:
   * **Name:** `GLPI`
   * **Application Type:** Free / Custom SAML
   * **Service Provider Entity ID:** Paste your **Entity ID** from Part 1 (`https://glpi.yourcompany.com/` — **including the trailing slash `/`**)
   * **Assertion Consumer Service (ACS) URL:** Paste your **AcsUrl** from Part 1 (`https://glpi.yourcompany.com/plugins/samlsso/front/acs/1`)
   * **User ID:** Select `Email` (or `User Principal Name` / `sAMAccountName` — this becomes the SAML `NameId`, which `samlSSO` maps automatically to GLPI's `username`)
   * **Single Logout URL (Optional):** Paste your **SloUrl** from Part 1
   * **Signature Algorithm:** `SHA-256`
3. Under **SAML Attributes**, click **Add Attribute** to expose profile fields for GLPI's **Claim Mapping** tab:
   * `email` -> `mail`
   * `firstName` -> `givenName`
   * `lastName` -> `sn`
   * *(Optional)* `phone` -> `telephoneNumber`
   * *(Optional)* `groups` -> `memberOf` *(or AuthPoint group attribute)*
4. Click **Save**.

---

## Part 3: Finalize `samlSSO` Configuration (GLPI)

1. In WatchGuard AuthPoint's Resources list, click the three-dots menu next to your **GLPI** resource and download the **Metadata** XML file (or view certificate/URL details).
2. Open the downloaded XML file in a text editor and copy `entityID`, `SingleSignOnService` `Location` (`HTTP-Redirect`), `SingleLogoutService` `Location`, and `X509Certificate`.
3. Configure the exact values below in GLPI (**Setup > Plugins > samlSSO > WatchGuard AuthPoint**):

| Tab | Setting | Value to Configure |
| :--- | :--- | :--- |
| **General** | `FRIENDLY NAME` / `IS ACTIVE` / `DEBUG` | `WatchGuard AuthPoint` / `On` / `Off` *(after testing)* |
| **Transit** | `REQUESTS PROXIED` / `VALIDATE XML` | `On` *(if behind reverse proxy)* / `On` |
| **Service provider** | `NAMEID FORMAT` | `Email Address` *(or `Unspecified` if `User ID` is `sAMAccountName`)* |
| **Identity provider** | `ENTITY ID` | `https://sp.authpoint.watchguard.com/<your-authpoint-id>` *(exact `entityID` from XML)* |
| **Identity provider** | `SSO URL` | Paste AuthPoint `SingleSignOnService` (`HTTP-Redirect`) URL |
| **Identity provider** | `SLO URL` | Paste AuthPoint `SingleLogoutService` URL *(optional)* |
| **Identity provider** | `REQ AUTHN CONTEXT` | **`none`** *(critical so AuthPoint Push / OTP authentication methods are accepted cleanly)* |
| **Identity provider** | `X509 CERTIFICATE` | Paste `X509Certificate` wrapped in `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` |
| **Security** | `STRICT` / `JIT USER CREATION` | `On` / `On` |
| **Security (Inbound)** | `REQUIRE SIGNED MESSAGES` / `REQUIRE SIGNED ASSERTIONS` / `REQUIRE NAMEID` | **`Off`** / **`On`** / **`On`** |
| **Claim Mapping** | **Mapping Tools -> Apply Preset** | **`Keycloak`** *(matches `email`, `firstName`, `lastName`, `phone`, `groups`; delete unused rows)* |

---

## Part 4: Add an AuthPoint Authentication Policy

1. In WatchGuard Cloud, navigate to **Configure > AuthPoint > Authentication Policies**.
2. Click **Add Policy** (or edit your existing SSO group policy).
3. Add the **GLPI** resource and select the user groups and authentication methods (Push, OTP, Password) required.
4. Click **Save**.

Open an incognito browser window, visit your GLPI login page, and click **WatchGuard AuthPoint** to test the sign-in!
