# Service provider
This tab contains information about GLPI (Service Provider) required by the Identity Provider (IdP). The Identity provider needs this information in order to allow samlRequests send by GLPI and as instruction where to send the samlResponse if authentication was succesfull. These paths are also included in the samlRequest and are used by the Identity provider to validate the origin is trusted.

## Entity ID
This is how GLPI will identify itself to the identity provider (IdP). This ID will be included in the samlRequest and will be used by the IdP to find the correct saml configuration, usually called an Application. Typo's are the most common issue here, so make sure to use the 'copy to clipboard' link to make sure you have the correct string.

Important is that the value is automatically derived from the GLPI configuration (Setup > General > General Setup > URL of the application). Make sure this fields contains a valid hostname that is accessible by the IdP and not some IP address or Internal address. 

## MetaUrl
If debug is enabled, the META url will expose the saml Configuration. This allows an IDP to automatically configure this service provider as a Saml application. We only expose the meta if debug is enabled for the given IdP because an attacker could use the meta service to ennumerate all configured IdPs. Only enable META for those IdPs that rely on it.

<img width="350" alt="image" src="https://github.com/user-attachments/assets/65f8e4f5-c7b9-489a-91fa-02de553ef428" />
<img width="350" alt="image" src="https://github.com/user-attachments/assets/bb88268c-bea1-4bbf-8637-f35eb4bc687b" />

We dont expose the meta data for good reasons, mainly to prevent unnecessary information disclosure related risks. The META exposes all critical details needed for an IdP to interact with the SP, but it also exposes them to potential attackers. This information can be used to craft detailed phishing messages, help reconnaissance and footprinting efforts without actuall probing or support targeted attacks at the exposed endpoints. Yes, the META makes configuration easier, but also makes the environment vulnerable for these risks. Our advice, do the work and ignore the META as an option.

## AcsUrl
This is the Assertion Consumer Service URL and contains the path where the IdP should send valid samlResponses after succesfull authentication. This is the singlemost important URL that needs to be configured with the IdP. Again make sure to use the copy to clipboard function to capture the full and correct URL.

## SP Certificate
This is the certificate YOU provide that can be used by the IdP to encrypt important assertions. This is also called the public key or public certificate. Its no problem exposing or sharing this. The plugin comes with a 'default' example certificate. DONT USE THIS CERTIFICATE. Replace it with your own. A self signed certificate is fine as long as its key is long enough and the certificate is valid. `samlsso/tools` provides a script that allows you to generate a new certificate (linux). Samlsso will try to validate the certificate but it requires openssl to do so. If openssl is not available the certificate validity cannot be checked. The field expects a BASE64 styled certificate

This certificate is called different things with different Identity providers. For instance in Entra this certificate is called 'verification certificate.' Please review the IdP documentation for more information.
<img width="350" alt="image" src="https://github.com/user-attachments/assets/4552c3cd-090e-4586-95dd-207647451771" />


## SP Private key
This is the private key that comes with the public certificate. The plugin will try to validate the certificates modulus. If the private key belongs to the certificate the setup will show valid certificate, else it will show an error stating that the private key doesnt match the certificate. The field expects a BASE64 styled private key. Make sure to NEVER EXPOSE this key to anyone or use this as configuration in the IdP or anywhere else. This key should remain safe or the whole certificate should be replaced. This key is used to decrypt encrypted messages from the IdP that where Encrypted with the SP certificate.

<img width="350" alt="image" src="https://github.com/user-attachments/assets/3faae954-dd22-45c0-b896-7b61feff3784" />


## NAMEID Format
This field instructs the IdP what kind of user identifier we want. This value is bound by the plugin to the User::NAME field and is used to find a corresponding user in the GLPI users table. The match is performed using both the bound 'NAME' and if provided the 'EMAIL' claim. This looks like:

`
#User::getOrCreateUser()

$user->getFromDBbyName($name)   // Try to locate by name->NameId, continue on ! fail.

$user->getFromDBbyEmail($email) // Try to locate by email->emailaddress

$user->getFromDBbyEmail($name)  // Try to locate by email if NameId was provisioned with an email. 

`

### emailAddress
This is the most common and most usefull for GLPI. This setting requests the IdP to use an emailAddress that we can then use to identify the user within GLPI.

### Persistent
This option requests the IdP to send a pseudonymous identifier that is stable for the user at this specific SP. Usually some kind of random string or UUID. `Ggr54tfg-98er-bnHY-pl83-kjh324dFG123` This is in most cases not very usefull for GLPI unless you use other claims to enrich the user further. This option requires JIT to be enabled.

### Transient
This option requests the IdP to send a temporary one-time-use identifier that will be different every single login session. This provides maximum privacy for the user because they cannot be tracked within GLPI. This option requires JIT to be enabled and will clutter the user table of GLPI.

### Unspecified
With this option we tell the IdP that we dont care and to use what ever was configured at the IdP.