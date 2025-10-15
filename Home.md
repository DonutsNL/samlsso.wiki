# Documentation

In order to understand the plugin and its configuration its important to first understand the SAML flow and what the various components are called. After this we will explain the plugin's functional capabilities step-by-step. This plugin uses the OneLogin/PHPSaml library for handling the SamlRequests and Responses. This library has some important limitations that we will also adress. Finally we will give a overview of common issues and where to look for a solution.

This plugin is maintained by me (Chris Gralike) in my off-time. Be aware of this limitation if you decide to start using this plugin. I have written the plugin with the upmost care and focus on security, but I can't give any guarantee its working nor security. That being said lets dive into it.

# SAML flow.
<img width="731" height="628" alt="image" src="https://github.com/user-attachments/assets/82dc10f2-e49d-4432-94fd-ccb8b72a349d" />

## Identity provider initiated flows
SAML supports 2 methods of authentication. The first is initiated by the Identity provider. In this flow the user usually visites a dashboard with applications that the user can 'click.' This click then results in the IDP generating a SAMLResponse and redirects the userbrowser to the designated application. After this redirect the browser immediatly provides the Service Provider with the generated samlResponse. From the Service provider the samlResponse was supplied Unsolicited because the service provider did not initiate the flow. For security reasons **Samlsso does not support this scenario**. We consider the potential risk for replay attacks resulting from misconfiguration of mis-use too big.



 