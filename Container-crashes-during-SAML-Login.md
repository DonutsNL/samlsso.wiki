If your entire GLPI Docker container crashes or instantly restarts when you try to log in via SAML, this is almost always a PHP Fatal Error caused by memory exhaustion.

When this happens, you **will not find any errors** in the GLPI application logs (like php-errors.log or sql-error.log). This is because the error is so severe it kills the PHP process before it can report this issue to the application.

## The most likely cause is a memory limit exceeded
The SAML authentication process requires parsing potentially large SAMLResponse XML document sent from your Identity Provider (IdP). This XML can be very large, especially if it includes user group memberships or certificates.

1. Your samlsso plugin receives this large XML file at its Acs (Assertion Consumer Service) endpoint.
2. The plugin uses the onelogin/php-saml library to parse this XML.
3. This parsing operation is complex and can consume a lot of memory.
4. Many default Docker containers have a low PHP memory_limit (e.g., 128MB).
5. If parsing the XML exceeds this limit, PHP triggers a Fatal Error, and the container stops.

## How to verify
In order to verify this condition, you must check the container's standard logs from the host machine (not from within GLPI). To be able to you must run this command on your docker host:
```bash
docker logs <your-glpi-container-name-or-id>
```
Look out for 'fatal' errors that look something like this.
```txt
PHP Fatal error: Allowed memory size of 134217728 bytes exhausted (tried to allocate X bytes) in /var/www/html/glpi/plugins/samlsso/vendor/onelogin/php-saml/...```

## Solution
Is to increase the memory available to PHP inside your container. In order to do so add the `PHP_INI_memory_limit` environment variable to your `docker-compose.yml file. 512MB is a safe value for SAML.
```YAML
services:
  glpi:
    image: glpi-project/glpi
    environment:
      # Increase the PHP memory limit
      - PHP_INI_memory_limit=512M
```

If you are using a docker run command add the flag: -e PHP_INI_memory_limit=512M or configure this directly in the php.ini file.


