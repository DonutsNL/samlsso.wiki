# TRANSIT

## COMPRESS REQUESTS
Tells phpsaml to compress the samlRequests send to the IdP. Most IdPs assume that compression is enabled. Meaning that in most cases request compression should be enabled.

## COMPRESS RESPONSES
Tells phpsaml to expect compressed samlResponses. Most IdPs will compress the samlResponse by default. If the IdP doesnt compress the samlResponses you can disable this option. Enabled by default.

## REQUESTS PROXIED
Saml heavily relies on the paths and urls pointing to both the SP and IdP and their alignment in the samlRequests and samlResponses. Proxied environments are prone of altering the source URLs and schema's used. For instance, a proxy might offload https effectively changing the idp exposed path from **http**://my.glpi.host/ to **https**://my.glpi.host/ or the whole path **http://intenal.address.tld/** to **https://external.address.tld** without the service provider being aware of the change. In effect the serviceprovider will generate the samlRequest containing invalid or unreachable URLs for the identity provider. This will cause either the Idp or the SP to invalidate the received samlMessage.

When REQUESTS PROXIED is enabled samlsso will also try to parse proxy headers like X_FORWARDED_FOR in an attempt to match those addresses. Proxying is a very advanced topic. What ever you do, make sure the DNS names and schema's align between the SP and the IdP. If everything fails you can consider to disable 'strict' in the security tab.

## VALIDATE XML
When enabled phpsaml will be instructed to validate the received samlResponses. This option requires the security option 'strict' to be enabled.

## RELAX DESTINATION VALIDATION
Allow samlResponses to have a blank destination field.

## LOWER CASE ENCODING
Compatibility option for ADFS implementations.