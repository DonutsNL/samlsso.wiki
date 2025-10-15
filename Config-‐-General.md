# General tab config options
The general tab lets you manipulate the behaviour of the login screen. Important: with 'Security>enforce' enabled, the login screen might not become visible to the user.

<img width="612" height="380" style="max-width:250px;" alt="image" src="https://github.com/user-attachments/assets/a906fc34-74b5-4c94-828e-1fe89709cf74" />

## FRIENDLY NAME
The friendly name will be shown with the login button on the login screen. In our example the friendly name was configured to be 'Entra test.' Be aware that names that are too long will be shortend automatically to make sure to keep a clean login page.

<img width="325" height="292" style="max-width:250px;" alt="image" src="https://github.com/user-attachments/assets/ec515fac-0b1a-44bc-ae86-edaa6364b43b" />

## LOGIN ICON
GLPI includes the [Free font awsome icons](https://fontawesome.com/search?ic=free&o=r). You can use the font awsome site to find the class selectors you want and configure them in this field to change the logo of the login button. In our example 'microsoft'.
<img width="1246" height="435" style="max-width:250px;" alt="image" src="https://github.com/user-attachments/assets/84fa26fc-f953-40ec-b919-11773176acef" />

## USERDOMAIN
The username used to login to most IdPs are formatted as an email adres. i.e. John.doe@somedomain.tld. If you configure this field with somedomain.tld a few things will happen. First the saml login-button for this IdP will be removed from the loginscreen. The password field, source and remember me options will also be removed from the loginscreen, leaving the username and login button as shown below. Any Idp that is not configured with the userdomain property will still be shown as a button. Now when a user enters its username@somedomain.tld in the login field, samlsso will match the domain with the IDP that holds this domain and will initiate the samllogin with that idp. For none-enforced configurations this is the adviced config as it doesnt expose the IDP configurations available to the instance via the buttons. The setup will also indicate that the button isnt visable with this config.

<img width="425" height="585" style="max-width:250px;" alt="image" src="https://github.com/user-attachments/assets/8a040051-7f49-4555-9977-289f6aaea9bc" />
<img width="605" height="561" style="max-width:250px;" alt="image" src="https://github.com/user-attachments/assets/6f251236-6342-4fc9-8e8f-993dab42f69a" />







