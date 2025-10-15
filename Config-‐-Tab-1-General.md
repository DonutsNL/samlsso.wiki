# General tab config options
The general tab lets you manipulate the behaviour of the login screen. Important: with 'Security>enforce' enabled, the login screen might not become visible to the user.

<img width="350" alt="image" src="https://github.com/user-attachments/assets/a906fc34-74b5-4c94-828e-1fe89709cf74" />

## FRIENDLY NAME
The friendly name will be shown with the login button on the login screen. In our example the friendly name was configured to be 'Entra test.' Be aware that names that are too long will be shortend automatically to make sure to keep a clean login page.

<img width="350" alt="image" src="https://github.com/user-attachments/assets/3d78a436-9e8d-455c-8aca-659db18fb940" />

## LOGIN ICON
GLPI includes the [Free font awsome icons](https://fontawesome.com/search?ic=free&o=r). You can use the font awsome site to find the class selectors you want and configure them in this field to change the logo of the login button. In our example 'microsoft'.

<img width="350" alt="image" src="https://github.com/user-attachments/assets/0a770c62-77d2-4ca2-ae0a-d0ef1794de9e" />

## USERDOMAIN
The username used to login to most IdPs are formatted as an email adres. i.e. John.doe@somedomain.tld. If you configure this field with somedomain.tld a few things will happen. First the saml login-button for this IdP will be removed from the loginscreen. The password field, source and remember me options will also be removed from the loginscreen, leaving the username and login button as shown below. Any Idp that is not configured with the userdomain property will still be shown as a button. Now when a user enters its username@somedomain.tld in the login field, samlsso will match the domain with the IDP that holds this domain and will initiate the samllogin with that idp. For none-enforced configurations this is the adviced config as it doesnt expose the IDP configurations available to the instance via the buttons. The setup will also indicate that the button isnt visable with this config.

<img width="350" alt="image" src="https://github.com/user-attachments/assets/1cbd4ce6-22fd-4c3b-9dbc-ad7c7c03984b" />
<img width="350" alt="image" src="https://github.com/user-attachments/assets/965b9b5c-3172-4403-b02d-f18a2c1d6246" />

You can re-enable the hidden loginfields at any time, for instance if you need to login with a local user by adding the URL parameter **`?bypass=1.`** i.e. **`https://my.glpi.instan/?bypass=1`**

<img width="350" alt="image" src="https://github.com/user-attachments/assets/ae8980f2-3a6b-4597-b598-a3a842bc1d04" />

## COMMENTS
Dont have a specific function in the plugin. You can use this to add specifics relevant for team mates or later reference. A common use is adding ticket numbers or customer requests etc where specific configurations where made.

## IS ACTIVE
Toggles the IDP configuration enabled or disabled. Disabled configurations cannot be used to authenticate and will not show a button on the login page. It allows you to configure but not yet publish IDP configurations.

## DEBUG
Will force the plugin to perform additional logging and expose the META services. It will also show additional information in the setup to make very clear that debugging is enabled. This toggle also allows us to add additional debuggin features in the future.

<img width="350" alt="image" src="https://github.com/user-attachments/assets/497e43a9-0c20-4aac-8d35-bfb167a2cf74" />







