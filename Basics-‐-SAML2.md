# Documentation

In order to understand the plugin and its configuration its important to first understand the SAML flow and what the various components are called. After this we will explain the plugin's functional capabilities step-by-step. This plugin uses the OneLogin/PHPSaml library for handling the SamlRequests and Responses. This library has some important limitations that we will also adress. Finally we will give a overview of common issues and where to look for a solution.

This plugin is maintained by me (Chris Gralike) in my off-time. Be aware of this limitation if you decide to start using this plugin. I have written the plugin with the upmost care and focus on security, but I can't give any guarantee its working nor security. That being said lets dive into it.

# SAML flow.
<img width="550" height="471" alt="image" src="https://github.com/user-attachments/assets/06c56ca8-1403-434c-ad8a-08b034db649b" />

SAML supports 2 methods of authentication:

## Service provider initiated authentication flow
The Samlsso plugin was designed with this -maximum security- scenario in mind. 

* (a) The flow starts with an user opening the GLPI application. 
* (b) Depending on the samlsso configuration the user is either presented with a choice, auth is enforced or the correct username and domain should be provided. 
* (c) When the correct IDP is found the samlsso will use onelogin/phpsaml to generate a so called 'samlRequest.' This samlRequest is (optionally) encrypted with the SP certificate. Then userbrowser is redirected to the configured Idp logon url. The samlRequest is added to the redirect URL (GET method).
* (d) The IDP will evaluate the received samlRequest. An important notion here is that all the urls inside the request are validated before being processed. Its essential that these urls (available in the samlsso setup and idp setup) align. The IdP will then authenticate the user. SAML allows the SP to send additional 'conditions' that must be met in order for the auth to be accepted by the SP. These are all handled by the IdP. If authentication is succesfull the IdP generates a samlResponse and sign that with its IdP certificate. If a SP certificate was provided the message can also be encrypted using the provided SP certificate. It then sends a redirect request to the users browser with the samlResponse attached. The redirect is targetted at the Assertion Consumer Service (acs) url provided by samlsso. Samlsso expects this samlResponse to be delivered at the acs using the HTTP POST binding. We also capture the GET-binding so this approach 'might work'. Be aware though that its maximum length is limited and might not contain the full samlResponse corrupting it in the process. Another reason is that it exposes the samlResponse in a user readable location which is poor security practice. Therefor we dont officially support using the GET-binding for samlResponses and strongly suggest using the POST-binding instead.
* (e) Samlsso will use the IdP certificate to validate the signature of the samlResponse and then try to use the configured SP certificate to unencrypt the received samlResponse (if encryption was used). If the samlResponse was parsed succesfully samlsso will be able to read and validate its contents. Here it will try to find information about the user trying to login. At the bare minimum it will try to match the NameId against an existing user. If that fails it will try to use any provided email address claim to find a valid user using that. If the user doesnt exist and Just In Time (JIT) usercreation is enabled it will create a user on the fly using the GLPI defaults or the samlsso user creation rules (these are not the same as the GLPI user creation rules) configured. If there is a valid user to login the plugin will authenticate the user with GLPI and perform a final redirect back to the GLPI index.
    

## Identity provider initiated authentication flow
 The first is initiated by the Identity provider. In this flow the user usually visites a dashboard with applications that the user can 'click.' This click then results in the IDP generating a SAMLResponse and redirects the userbrowser to the designated application. After this redirect the browser immediatly provides the Service Provider with the generated samlResponse. From the Service provider the samlResponse was supplied Unsolicited because the service provider did not initiate the flow. For security reasons **Samlsso does not support this scenario**. We consider the potential risk for replay attacks resulting from misconfiguration of mis-use too big.

There is a work-arround if you want to use a dashboard with applications that initiates the authentication flow without user interaction.
See: **externaly triggered idp sign-on.**


 