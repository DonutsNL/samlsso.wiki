# Under the Hood: `onelogin/php-saml`, `Strict` Mode & Certificate Dependencies

Underneath its GLPI interface, `samlSSO` delegates SAML 2.0 XML construction, X.509 signature verification, and XML encryption to **[`onelogin/php-saml`](https://github.com/SAML-Toolkits/php-saml)** (`^4.2`) and **`robrichards/xmlseclibs`**.

Upstream `php-saml` documentation is written for PHP library developers rather than system administrators, and several settings across `samlSSO`'s tabs interact in non-obvious ways — for instance, turning **`STRICT`** off silently disables XML schema validation and several inbound security toggles, while enabling certain IdP features requires an SP certificate even when the corresponding toggle in GLPI is `Off`.

This page translates every `onelogin/php-saml` option into plain administrator terms, maps every UI toggle to its underlying `$settings` key, and documents the exact **`Strict` mode** and **certificate** dependencies.

---

## 1. Two Validation Layers: `samlSSO` vs. `onelogin/php-saml`

When a user signs in, two distinct layers validate the handshake. Understanding which layer owns which check explains why some protections stay active even if you temporarily turn `Strict` off:

```mermaid
flowchart LR
    REQ["Inbound HTTP-POST to /front/acs/{id}"] --> L1["Layer 1: samlSSO State Machine (Acs & LoginState)"]
    L1 --> L2["Layer 2: onelogin/php-saml (Response & XMLSecLibs)"]
    L2 --> L3["User Provisioning & JIT Rules (ClaimMap & User)"]
```

| Layer | Component | What It Enforces | Affected by `STRICT` Toggle? |
| :--- | :--- | :--- | :--- |
| **Layer 1** | `samlSSO` (`LoginFlow`, `LoginState`, `Acs`) | Active IdP check (`is_active = 1`), solicited session state (`Phase 2`), `Request Timeout` window, `RelayState` token binding, `SubjectConfirmationData/@InResponseTo` match against outbound `AuthnRequest` ID, `Response/@ID` + `Assertion/@ID` replay rejection, duplicate attribute rejection, and local `DB_GLPI` account-collision blocking. | **No — Always enforced.** |
| **Layer 2** | `onelogin/php-saml` (`Settings`, `Auth`, `Response`, `LogoutRequest`) | Outbound `AuthnRequest` / `LogoutRequest` / `Metadata` XML generation, `RSA-SHA256` Redirect query signing, `<EncryptedAssertion>` / `<EncryptedID>` decryption, XML-DSig verification against `idp.x509cert`, XSD schema checks, and SAML 2.0 protocol envelope checks (`Destination`, `Audience`, `Issuer`, `Conditions` timestamps). | **Partially — Protocol & Inbound toggles depend on `STRICT = On`!** |

---

## 2. Complete UI-to-`php-saml` Settings Translation Table

When `samlSSO` initializes `OneLogin\Saml2\Auth` or `OneLogin\Saml2\Settings`, `ConfigEntity::getPhpSamlConfig()` builds the `$settings` array below. Notice in particular that three sliders on the **Transit** tab actually populate `php-saml`'s `security` sub-array:

| `samlSSO` Tab & UI Label | DB Column | `php-saml` `$settings` Key | New Profile Default | How `php-saml` Uses It |
| :--- | :--- | :--- | :--- | :--- |
| **General > DEBUG** | `debug` | `debug` *(+ `samlSSO` log/meta gate)* | `Off` | In `php-saml`, prints raw `ValidationError` and libxml XSD error details. In `samlSSO`, **also** unredacts error screens/logs **and** exposes `/plugins/samlsso/front/meta/{id}`. |
| **Transit > COMPRESS REQUESTS** | `compress_requests` | `compress.requests` | `On` | Applies `gzdeflate()` before Base64-encoding outbound `HTTP-Redirect` `<AuthnRequest>` and `<LogoutRequest>` payloads. Almost all IdPs expect this `On`. |
| **Transit > COMPRESS RESPONSES** | `compress_responses` | `compress.responses` | `On` | Controls whether `php-saml` `gzdeflate()`-compresses **outbound `<LogoutResponse>`** redirects. *(Inbound `HTTP-POST` `SAMLResponse` messages are Base64-only per the SAML 2.0 spec and are never deflate-compressed.)* |
| **Transit > REQUESTS PROXIED** | `proxied` | `Utils::setProxyVars(true)` | `Off` | Tells `php-saml` to reconstruct GLPI's current URL from `X-Forwarded-Proto`, `X-Forwarded-Host`, and `X-Forwarded-Port` instead of internal Apache/Nginx socket values during `Destination` checks. |
| **Transit > LOWER CASE ENCODING** | `lowercase_url_encoding` | `security.lowercaseUrlencoding` | `On` | Switches outbound `HTTP-Redirect` signature canonicalization between RFC 3986 `rawurlencode()` (`On`) and legacy form `urlencode()` (`Off`). Designed for Microsoft ADFS Redirect signature compatibility. |
| **Transit > VALIDATE XML** | `validate_xml` | `security.wantXMLValidation` | `On` | Validates inbound XML against `saml-schema-protocol-2.0.xsd`. **Ignored completely unless `Security > STRICT` is also `On`!** |
| **Transit > RELAX DEST VALIDATION** | `validate_destination` | `security.relaxDestinationValidation` | `Off` | When `STRICT = On`, permits an **empty** `Destination=""` attribute on `<samlp:Response>` / `<samlp:LogoutRequest>`. Does **not** forgive a *wrong* non-empty URL. |
| **Service provider > Entity ID** *(read-only)* | *(derived)* | `sp.entityId` | `$CFG_GLPI['url_base'] . '/'` | **Includes a trailing slash** (e.g., `https://glpi.example.com/`). Placed in outbound `<saml:Issuer>` and matched strictly (`===`) against inbound `<saml:Audience>`. |
| **Service provider > AcsUrl** *(read-only)* | *(derived)* | `sp.assertionConsumerService.url` | `.../front/acs/{id}` | Placed in `AssertionConsumerServiceURL` (`HTTP-POST` binding) and checked against inbound `Destination` and `Recipient`. |
| **Service provider > SloUrl** *(read-only)* | *(derived)* | `sp.singleLogoutService.url` | `.../front/logout` | Advertised in SP Metadata (`HTTP-Redirect` binding). Both `/front/logout` and `/front/logout/{id}` are routed by `samlSSO`. |
| **Service provider > NAMEID FORMAT** | `sp_nameid_format` | `sp.NameIDFormat` | `emailAddress` | Emits `<samlp:NameIDPolicy Format="..." AllowCreate="true"/>` inside every outbound `AuthnRequest`. |
| **Service provider > SP CERTIFICATE** | `sp_certificate` | `sp.x509cert` | *(empty)* | GLPI's public X.509 PEM certificate. Published in SP Metadata and uploaded to the IdP when request signing or assertion encryption is used. |
| **Service provider > SP PRIVATE KEY** | `sp_private_key` | `sp.privateKey` | *(empty)* | GLPI's private PEM key (resolved from `db`, `file`, `env`, or `define`). Signs outbound requests/metadata and decrypts inbound `<EncryptedAssertion>` / `<EncryptedID>`. |
| **Identity provider > ENTITY ID** | `idp_entity_id` | `idp.entityId` | *(Azure example)* | Checked strictly (`===`) against `<saml:Issuer>` inside inbound responses and assertions when `STRICT = On`. |
| **Identity provider > SSO URL** | `idp_single_sign_on_service` | `idp.singleSignOnService.url` | *(Azure example)* | Target URL where `php-saml` redirects browsers with `?SAMLRequest=...` (`HTTP-Redirect` binding only). |
| **Identity provider > SLO URL** | `idp_single_logout_service` | `idp.singleLogoutService.url` | *(Azure example)* | Target URL where `php-saml` redirects browsers during Single Logout (`HTTP-Redirect` binding only). |
| **Identity provider > REQ AUTHN CONTEXT** | `requested_authn_context` | `security.requestedAuthnContext` | `none` (`false`) | When `none`, passes `false` so `php-saml` omits `<RequestedAuthnContext>`. Otherwise sends the selected SAML 2.0 `AuthnContextClassRef` URNs. |
| **Identity provider > AUTHN COMPARISON** | `requested_authn_context_comparison` | `security.requestedAuthnContextComparison` | `exact` | Sets `Comparison="exact\|minimum\|better\|maximum"` on `<RequestedAuthnContext>` (ignored when `REQ AUTHN CONTEXT = none`). |
| **Identity provider > X509 CERTIFICATE** | `idp_certificate` | `idp.x509cert` | *(required)* | **Mandatory.** Verifies inbound IdP XML signatures on `<Response>`, `<Assertion>`, `<LogoutRequest>`, and `<LogoutResponse>`, and encrypts outbound `NameID` in `LogoutRequest` when `ENCRYPT NAMEID = On`. |
| **Security > STRICT** | `strict` | `strict` | `On` | Master protocol-validation switch in `php-saml`. See Section 3 below for every dependent check. |
| **Security > REQUIRE SIGNED MESSAGES** | `security_wantmessagessigned` | `security.wantMessagesSigned` | `Off` | Requires the outer `<samlp:Response>` (and `<samlp:LogoutRequest>`) envelope itself to carry an IdP signature (`STRICT` required). |
| **Security > REQUIRE SIGNED ASSERTIONS** | `security_wantassertionssigned` | `security.wantAssertionsSigned` | `On` | Requires the inner `<saml:Assertion>` element to carry its own IdP signature (`STRICT` required). |
| **Security > REQUIRE ENCRYPTED ASSERTIONS** | `security_wantassertionsencrypted` | `security.wantAssertionsEncrypted` | `Off` | Rejects unencrypted `<saml:Assertion>` elements (`STRICT` required) and adds `<KeyDescriptor use="encryption">` to SP Metadata. |
| **Security > REQUIRE NAMEID** | `security_wantnameid` | `security.wantNameId` | `On` | Requires `<saml:NameID>` to exist and (under `STRICT`) contain a non-empty value. |
| **Security > ENCRYPT NAMEID** | `security_nameidencrypted` | `security.nameIdEncrypted` | `Off` | Encrypts the `<saml:EncryptedID>` inside outbound `<samlp:LogoutRequest>` messages using `idp.x509cert`. |
| **Security > SIGN AUTHN REQUEST** | `security_authnrequestssigned` | `security.authnRequestsSigned` | `Off` | Appends `&SigAlg=...&Signature=...` (`RSA-SHA256`) to outbound `AuthnRequest` Redirect URLs using `sp.privateKey`. |
| **Security > FORCE RE-AUTHENTICATION** | `force_authn` | `security.forceAuthn` *(via `login()`)* | `Off` | Adds `ForceAuthn="true"` to `<samlp:AuthnRequest>`, asking the IdP to challenge the user interactively even if an IdP session cookie exists. |
| **Security > SIGN LOGOUT REQUEST** | `security_logoutrequestsigned` | `security.logoutRequestSigned` | `Off` | Signs outbound `LogoutRequest` Redirect URLs with `sp.privateKey`. |
| **Security > SIGN LOGOUT RESPONSE** | `security_logoutresponsesigned` | `security.logoutResponseSigned` | `Off` | Signs outbound `LogoutResponse` Redirect URLs with `sp.privateKey`. |
| **Security > SIGN SP METADATA** | `security_signmetadata` | `security.signMetadata` | `Off` | Embeds an XML-DSig signature inside the XML served at `/front/meta/{id}` using `sp.privateKey` + `sp.x509cert`. |

### Hardcoded Cryptographic Floors & Unexposed `php-saml` Defaults
To prevent weak legacy defaults without cluttering the UI, `samlSSO` pins several `php-saml` parameters automatically:
* **Outbound Signature & Digest Algorithms:** Always pinned to **`RSA-SHA256`** (`http://www.w3.org/2001/04/xmldsig-more#rsa-sha256`) and **`SHA-256`** (`http://www.w3.org/2001/04/xmlenc#sha256`). Deprecated SHA-1 signing is never used.
* **Protocol Bindings:** Outbound `AuthnRequest` / `LogoutRequest` always use `HTTP-Redirect`; inbound `SAMLResponse` at `/front/acs/{id}` always uses `HTTP-POST`.
* **Duplicate Attribute Rejection (`allowRepeatAttributeName = false`):** `php-saml` rejects assertions containing two `<saml:Attribute>` elements with the same `Name` (use multiple `<saml:AttributeValue>` children inside one `<saml:Attribute>` instead).
* **Clock Drift Tolerance (`ALLOWED_CLOCK_DRIFT = 180`):** `php-saml` grants a **3-minute (180-second)** grace window on `NotBefore` and `NotOnOrAfter` assertion timestamps to absorb minor NTP jitter.

---

## 3. Deep Dive: The `STRICT` Mode Dependency Matrix

Administrators sometimes turn **`STRICT`** off temporarily when troubleshooting a reverse-proxy or `Audience` error without realizing how much `php-saml` stops checking.

### What Runs When `STRICT = Off` vs. `STRICT = On`

| Validation Check | When `STRICT = Off` | When `STRICT = On` *(Production Standard)* |
| :--- | :--- | :--- |
| **`samlSSO` Solicited State (`Phase 2`), `InResponseTo` & Replay Check** | **Enforced** (by `samlSSO`) | **Enforced** (by both `samlSSO` & `php-saml`) |
| **At least ONE valid IdP Signature (`<Response>` OR `<Assertion>`)** | **Enforced!** `php-saml` *never* accepts a completely unsigned response. | **Enforced** |
| **Decryption of `<EncryptedAssertion>` / `<EncryptedID>` (if sent by IdP)** | **Executed** (requires `SP PRIVATE KEY`) | **Executed** (requires `SP PRIVATE KEY`) |
| **SAML `Version="2.0"`, `Status == Success` & Single `<Assertion>`** | **Enforced** | **Enforced** |
| **`Transit > VALIDATE XML` (XSD Schema Check)** | **Bypassed** (UI warns slider does nothing) | **Enforced** if `VALIDATE XML = On` |
| **`Security > REQUIRE SIGNED MESSAGES` (`<samlp:Response>` signed)** | **Bypassed** (auto-set to `Off` on save) | **Enforced** if `REQUIRE SIGNED MESSAGES = On` |
| **`Security > REQUIRE SIGNED ASSERTIONS` (`<saml:Assertion>` signed)** | **Bypassed** (auto-set to `Off` on save) | **Enforced** if `REQUIRE SIGNED ASSERTIONS = On` |
| **`Security > REQUIRE ENCRYPTED ASSERTIONS`** | **Bypassed** (auto-set to `Off` on save) | **Enforced** if `REQUIRE ENCRYPTED ASSERTIONS = On` |
| **`Security > REQUIRE NAMEID` (non-empty `NameID`)** | **Bypassed** (auto-set to `Off` on save) | **Enforced** if `REQUIRE NAMEID = On` |
| **`Destination` URL matches GLPI `AcsUrl`** | **Bypassed** | **Enforced** (uses `REQUESTS PROXIED` & `RELAX DEST VALIDATION`) |
| **`Audience` matches GLPI `Entity ID` (`https://glpi.../` )** | **Bypassed** | **Enforced** (exact `===` string match) |
| **`Issuer` matches configured `IdP Entity ID`** | **Bypassed** | **Enforced** (exact `===` string match) |
| **`NotBefore` / `NotOnOrAfter` Timestamp Validity (`±180s`)** | **Bypassed** | **Enforced** |
| **`SubjectConfirmation` (`Method="...bearer"` & `Recipient`)** | **Bypassed** | **Enforced** |

> [!IMPORTANT]
> **Automatic UI Synchronization When Saving `STRICT = Off`:**
> Because `php-saml` ignores `wantMessagesSigned`, `wantAssertionsSigned`, `wantAssertionsEncrypted`, and `wantNameId` whenever `strict` is `false`, `samlSSO` **automatically switches those four Inbound Security sliders to `Off`** when you save a configuration with `STRICT = Off` so the UI never gives a false sense of security.
> **When you turn `STRICT` back `On` after debugging, remember to re-enable `REQUIRE SIGNED ASSERTIONS` and `REQUIRE NAMEID` before saving!**

---

## 4. Certificate & Key Dependency Matrix ("Which Certificate Do I Need?")

SAML uses asymmetric X.509 certificates for **signing** and **encryption** — completely separate from your HTTPS web server certificate (Let's Encrypt / commercial TLS).

* **You NEVER need to purchase a commercial CA certificate for SAML.** Self-signed certificates generated via **Service provider > Generate Keypair** are standard across Entra ID, Okta, Keycloak, Google Workspace, ADFS, and Ping.
* **For a standard SAML setup (signed assertions, unencrypted assertions, unsigned `AuthnRequest`), only the IdP's public `X509 CERTIFICATE` is used on the wire.** Still, generating an SP keypair up front is good practice so your configuration is ready if you enable signing or encryption later.

```mermaid
flowchart TD
    subgraph IDP_CERT["Uses Identity Provider X509 CERTIFICATE (Public)"]
        I1["Verify inbound IdP signature on SAMLResponse / Assertion / Logout"]
        I2["Encrypt outbound NameID in LogoutRequest (when ENCRYPT NAMEID = On)"]
    end
    subgraph SP_PAIR["Uses GLPI SP CERTIFICATE (Public) + SP PRIVATE KEY (Secret)"]
        S1["SIGN AUTHN REQUEST / LOGOUT REQUEST / LOGOUT RESPONSE: GLPI signs with SP Private Key -> Upload SP Certificate to IdP!"]
        S2["Encrypted Assertions / Encrypted NameID from IdP: IdP encrypts with GLPI SP Certificate -> GLPI decrypts with SP Private Key!"]
        S3["SIGN SP METADATA: GLPI signs /front/meta/{id} XML with SP Private Key"]
    end
```

### Exact Per-Feature Certificate Requirements

| Feature / Scenario | Needs `Identity provider > X509 CERTIFICATE`? | Needs `Service provider > SP CERTIFICATE` + `SP PRIVATE KEY`? | Must You Upload GLPI's `SP CERTIFICATE` into the IdP Console? |
| :--- | :--- | :--- | :--- |
| **Basic Login (`REQUIRE SIGNED ASSERTIONS` / `REQUIRE SIGNED MESSAGES`)** | **Yes (Mandatory)** — verifies the IdP's signature. | No (not used during basic login). | **No.** |
| **`SIGN AUTHN REQUEST = On`** | Yes | **Yes** — GLPI signs the redirect with `SP PRIVATE KEY` *(auto-disabled on save if SP keypair is missing/mismatched)*. | **Yes!** Upload `SP CERTIFICATE` to the IdP's *Request Signature Verification* setting, or the IdP will reject GLPI's login redirect. |
| **`SIGN LOGOUT REQUEST` / `SIGN LOGOUT RESPONSE = On`** | Yes | **Yes** — GLPI signs SLO redirects with `SP PRIVATE KEY` *(auto-disabled on save if SP keypair is missing)*. | **Yes!** Upload `SP CERTIFICATE` to the IdP's *SLO Verification* setting. |
| **`REQUIRE ENCRYPTED ASSERTIONS = On`** | Yes | **Yes** — GLPI decrypts `<EncryptedAssertion>` using `SP PRIVATE KEY`. | **Yes!** Upload `SP CERTIFICATE` to the IdP's *Token / Assertion Encryption* setting so the IdP knows what public key to encrypt with. |
| **IdP sends Encrypted Assertions while `REQUIRE ENCRYPTED ASSERTIONS = Off`** | Yes | **Yes!** Even if GLPI didn't *demand* encryption, `php-saml` sees `<EncryptedAssertion>` in the XML and throws `PRIVATE_KEY_NOT_FOUND` unless `SP PRIVATE KEY` matches the `SP CERTIFICATE` uploaded to the IdP. | Already uploaded at IdP. |
| **`ENCRYPT NAMEID = On`** | **Yes** — encrypts `<EncryptedID>` in outbound `LogoutRequest` using `idp.x509cert`. | **Yes** — `samlSSO` requires a valid SP keypair before allowing Outbound Security toggles *(auto-disabled on save otherwise)*. | No (uses IdP's cert). |
| **`SIGN SP METADATA = On`** | Yes | **Yes** — signs `/front/meta/{id}` XML. | Only if your IdP validates metadata signatures on import. |

> [!TIP]
> **`MetaUrl` Encryption Certificate Caveat:**
> In `onelogin/php-saml`, `Settings::getSPMetadata()` always publishes `<md:KeyDescriptor use="signing">` in `/front/meta/{id}`, **but only includes `<md:KeyDescriptor use="encryption">` if `REQUIRE ENCRYPTED ASSERTIONS = On`**! If your IdP imports SP metadata via XML (Keycloak, ADFS, PingFederate, Authentik) and you plan to use encrypted assertions, enable **`REQUIRE ENCRYPTED ASSERTIONS`** and save **before** exporting `MetaUrl`.

---

## 5. Six Subtle `php-saml` Traps & How to Avoid Them

### 1. `REQUIRE SIGNED MESSAGES` vs. `REQUIRE SIGNED ASSERTIONS`
A SAML 2.0 response has two nested layers: an outer `<samlp:Response>` envelope and an inner `<saml:Assertion>` containing the user's identity and claims. Different IdPs sign different layers by default:
* **Signs Inner `<Assertion>` Only by Default:** Microsoft Entra ID, Okta, Google Workspace *(unless "Signed response" is checked)*, Microsoft ADFS, OneLogin, JumpCloud.
  * *Result:* Leave **`REQUIRE SIGNED ASSERTIONS = On`** and **`REQUIRE SIGNED MESSAGES = Off`** (unless you explicitly change the IdP to sign both *"Assertion and Response"*). Turning `REQUIRE SIGNED MESSAGES = On` against default Entra ID or Okta will fail with `The Message of the Response is not signed and the SP require it`!
* **Signs Both `<Response>` and `<Assertion>` (When Configured):** Keycloak (`Sign documents` + `Sign assertions`), Entra ID (`Sign SAML response and assertion`).

### 2. The Trailing Slash on `Entity ID` (`Invalid audience`)
`samlSSO` constructs GLPI's Service Provider `Entity ID` as `$CFG_GLPI['url_base'] . '/'` — meaning **it always ends with a trailing slash `/`**, for example:
```text
https://glpi.example.com/
```
Under `STRICT = On`, `php-saml` compares `<saml:Audience>` and `<saml:Issuer>` with PHP's strict `===` operator:
* If you type `https://glpi.example.com` *(no slash)* into your IdP instead of using the **Copy** button on GLPI's **Service provider** tab (`https://glpi.example.com/`), login fails with:
  `Invalid audience for this Response (expected 'https://glpi.example.com/', got 'https://glpi.example.com')`.
* Likewise on the **Identity provider** tab: Entra ID's `IdP Entity ID` ends with a slash (`https://sts.windows.net/<tenant-id>/`), whereas Okta (`http://www.okta.com/<id>`), Keycloak (`https://sso.example.com/realms/<realm>`), and ADFS (`http://adfs.example.com/adfs/services/trust`) do **not**. Always copy-paste verbatim.

### 3. `RELAX DEST VALIDATION` Will NOT Fix a Reverse-Proxy `http://` vs. `https://` Mismatch
Admins seeing `The response was received at http://glpi.../front/acs/1 instead of https://glpi.../front/acs/1` often try enabling **Transit > RELAX DEST VALIDATION**.
* **Why it doesn't help:** `relaxDestinationValidation` in `php-saml` *only* allows an IdP to omit `Destination` (`Destination=""`). Whenever `Destination` is non-empty, `php-saml` still compares it against GLPI's detected URL!
* **Actual fix:** Enable **Transit > REQUESTS PROXIED** and ensure your reverse proxy sends `X-Forwarded-Proto: https` and `X-Forwarded-Port: 443`.

### 4. `REQ AUTHN CONTEXT` (`none` vs. `PasswordProtectedTransport`)
In raw `onelogin/php-saml`, leaving `requestedAuthnContext` at its library default (`true`) injects `<saml:AuthnContextClassRef>urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport</saml:AuthnContextClassRef>` with `Comparison="exact"`.
* If a user authenticates with **Windows Hello for Business, a FIDO2 / WebAuthn passkey, Certificate-Based Auth, or passwordless Authenticator push**, the IdP did *not* use a password — so Entra ID aborts with `AADSTS75011` and Okta/Keycloak may reject the request.
* Keep **`REQ AUTHN CONTEXT` set to `none`** (which `samlSSO` translates to `false` in `php-saml`, omitting `<RequestedAuthnContext>` cleanly) unless a compliance policy requires forcing a specific authentication class.

### 5. Whole `<EncryptedAssertion>` (Supported) vs. `<EncryptedAttribute>` (Unsupported)
`onelogin/php-saml` fully supports encrypting the **entire assertion** (`<saml:EncryptedAssertion>`) and encrypting the subject identifier (`<saml:EncryptedID>`), **but it does NOT support per-attribute `<saml:EncryptedAttribute>` elements** (`ValidationError::ENCRYPTED_ATTRIBUTES`).
* In PingFederate, Shibboleth, or ADFS, if you want payload encryption, configure **Full Assertion Encryption** rather than encrypting individual claim attributes.

### 6. Private Key Passphrases (`-nodes` / `-noenc`)
`onelogin/php-saml` loads `sp.privateKey` non-interactively on every request via `XMLSecurityKey::loadKey()`. If you generate a keypair via OpenSSL CLI with a PEM passphrase (`-----BEGIN ENCRYPTED PRIVATE KEY-----`), PHP cannot type a password during an HTTP request and `validateCertKeyPairModulus()` will reject the key. Always generate unencrypted PEM keys (`openssl req ... -nodes`, or use the built-in **Generate Keypair** button) — `samlSSO` automatically encrypts the key at rest via `GLPIKey` when stored in the database.
