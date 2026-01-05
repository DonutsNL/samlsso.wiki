# Prerequisites
* Composer Installed: Ensure you have Composer installed on your system. make sure you have `composer` installed on the system by running the CLI command `composer --version`. If composer is missing (command not found), install composer for your distribution as explained on the composer site: https://getcomposer.org/doc/00-intro.md#installation-linux-unix-macos.
* Access to Plugin Root: You must be in the root directory of the plugin (where the composer.json file is located).

# Step-by-Step Update Instructions
***1. Navigate to the Plugin Directory:*** Open your terminal and change the directory to the plugin's root folder: 
    ```Bash
    cd /path/to/glpi/plugins/samlsso/
    ```
***2. Run the Update Command:*** Execute the following command to update the dependencies (such as onelogin/php-saml and robrichards/xmlseclibs) to the latest versions allowed by the composer.json file:
    ```Bash
    composer update
    ```
    * This command reads the composer.json file, calculates the latest compatible versions, and updates the composer.lock file.
    * It will install the updated files into the vendor/ directory.

***3. Optimize the Autoloader (Recommended):*** After updating, it is best practice to regenerate the autoloader with optimizations for better performance in the GLPI environment:
    ```Bash
    composer dump-autoload -o
    ```
    
***4. Verify the Update:*** You can check the currently installed versions of the libraries by viewing the vendor/composer/installed.json file or running:
    ```Bash
    composer show
    ```

***Core Libraries Updated***
By running these commands, you are updating the primary functional components of the plugin:
* OneLogin PHP-SAML: The toolkit used for SAML protocol handling and assertion validation.
* XML Security Libraries: The xmlseclibs package used for signing and encrypting the XML documents.

