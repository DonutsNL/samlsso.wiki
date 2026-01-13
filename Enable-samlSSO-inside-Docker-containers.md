# With special thanks to @andreaPress for drafting this wiki

I finally found a Docker setup that works properly with your plugin.
I believe the problems were not caused by the plugin itself, but rather that the official GLPI Docker documentation does not clearly explain the customizations required to make a plugin like SAMLSSO work.

All of this because, in my opinion, a PHP web application in 2025 should run on Docker or on shared web hosting for better maintainability and scalability.

Ultimately, the issue was related to cookies.
With the default Docker setup described in the GLPI documentation, the GLPI session cookie is missing cookie_secure = on and session.samesite = Lax.

To fix this, I applied a simple customization to the Docker configuration using a Dockerfile.

File: /opt/docker-compose.yaml
```
services:
  #GLPI
  glpi:
    build: ./glpi
    restart: "unless-stopped"
    volumes:
      - "./glpi/glpi:/var/glpi:rw"
      - "./glpi/php/conf.d/glpi.ini:/usr/local/etc/php/conf.d/glpi.ini:ro"
      - "./glpi/apache2/glpi-ssl.conf:/etc/apache2/sites-available/glpi-ssl.conf:ro"
      - "./certs:/etc/apache2/certs:ro"
    entrypoint: >
      bash -c "
      a2enmod ssl &&
      a2enmod rewrite &&
      a2ensite glpi-ssl &&
      apache2-foreground
      "
    env_file: .env
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "80:80"
      - "443:443"

  db:
    image: "mysql"
    restart: "unless-stopped"
    volumes:
       - "./glpi/mysql:/var/lib/mysql"
    environment:
      MYSQL_RANDOM_ROOT_PASSWORD: "yes"
      MYSQL_DATABASE: ${GLPI_DB_NAME}
      MYSQL_USER: ${GLPI_DB_USER}
      MYSQL_PASSWORD: ${GLPI_DB_PASSWORD}
    healthcheck:
      test: mysqladmin ping -h 127.0.0.1 -u $$MYSQL_USER --password=$$MYSQL_PASSWORD
      start_period: 5s
      interval: 5s
      timeout: 5s
      retries: 10
    expose:
      - "3306"
```

The parameter build: ./glpi will look for a Dockerfile inside the /opt/glpi folder.
The GLPI Dockerfile is located at /opt/glpi/Dockerfile.
This uses the latest official GLPI image and installs Apache2 SSL support.
```
FROM glpi/glpi:latest

USER root

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        apache2 \
        openssl \
        ca-certificates && \
    a2enmod ssl && \
    a2enmod socache_shmcb && \
    a2enmod rewrite && \
    rm -rf /var/lib/apt/lists/*
```

.env file - nothing changed from the official GLPI documentation
```
GLPI_DB_HOST=db
GLPI_DB_PORT=3306
GLPI_DB_NAME=glpi_database_name
GLPI_DB_USER=glpi_database_user
GLPI_DB_PASSWORD=glpi_database_password
```

The mounted volumes are these:
```
# GLPI persistent volume
- "./glpi/glpi:/var/glpi:rw"
# PHP custom settings
- "./glpi/php/conf.d/glpi.ini:/usr/local/etc/php/conf.d/glpi.ini:ro"
# Apache2 custom virtual host       
- "./glpi/apache2/glpi-ssl.conf:/etc/apache2/sites-available/glpi-ssl.conf:ro"
# custom SSL certificates 
- "./certs:/etc/apache2/certs:ro"
```

PHP custom settings /opt/glpi/php/conf.d/glpi.ini
```
# Session cookies security
session.cookie_httponly = on
session.cookie_samesite = "Lax"
session.cookie_secure = on
```

Apache 2 custom virtual host /opt/glpi/apache2/glpi-ssl.conf
```
<VirtualHost *:443>
    ServerName glpi.mysite.com

    DocumentRoot /var/www/glpi/public

    SSLEngine on
    SSLCertificateFile      /etc/apache2/certs/custom_public_bundle.crt
    SSLCertificateKeyFile   /etc/apache2/certs/custom_private.key
    SSLCertificateChainFile /etc/apache2/certscustom_chainbundle.crt

    <Directory /var/www/glpi/public>
        Require all granted
        AllowOverride All

        RewriteEngine On

        # Redirect all requests to GLPI router, unless file exists
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteRule ^(.*)$ index.php [QSA,L]
    </Directory>

    ErrorLog  ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

<VirtualHost *:80>
    ServerName glpi.mysite.com
    Redirect permanent / https://glpi.mysite.com/
</VirtualHost>
``` 

The Docker directive
```
    entrypoint: >
      bash -c "
      a2enmod ssl &&
      a2enmod rewrite &&
      a2ensite glpi-ssl &&
      apache2-foreground
      "
```

activates the glpi-ssl Apache site with SSL support.
I intentionally avoided using Nginx to keep things as simple as possible.

With this setup, I was able to fix the session expiration issue.

I hope this helps, and maybe you can integrate it into your documentation.

# Addition by [eduardomozart](https://github.com/eduardomozart) 

The glpi-project/glpi Docker image no longer exists, and the PHP_INI_memory_limit isn't supported on glpi/glpi Docker containers anymore. The updated procedure to apply custom PHP settings are available at: https://hub.docker.com/r/glpi/glpi#custom-php-configuration

Affected pages:

https://github.com/DonutsNL/samlsso/wiki/Container-crashes-during-SAML-Login
https://github.com/DonutsNL/samlsso/wiki/Troubleshooting-%22Session-Expired%22-error-with-Docker-Proxy
The GLPI application typically runs behind a web server (like Apache or Nginx) within its Docker container. When using a reverse proxy, the proxy handles the initial request and forwards it to the container. The key is ensuring that the proxy provides the correct headers (like X-Forwarded-Proto, X-Forwarded-Host, etc.) so that GLPI generates correct internal URLs (e.g., using https instead of http).

The official GLPI Docker image and recent GLPI versions are designed to correctly detect and use headers from standard reverse proxies out of the box, provided the proxy sends them correctly.

NPM (NGINX Proxy Manager) automatically adds the necessary X-Forwarded-* headers (e.g., X-Forwarded-Proto set to https) without Advanced configuration.

But when enabling the PHP directive session.cookie_secure, Symphony may not trust your reverse proxy, and the following error is thrown when accessing GLPI:

The web server is configured to allow session cookies only in a secure context (HTTPS). Therefore, you must access GLPI in a secure context to be able to use it.

It happens because of the following line in the GLPI PHP code:

https://github.com/glpi-project/glpi/blob/75849dca1fb306f3c2e539d1ea8f151b79d92160/src/Glpi/Kernel/Listener/RequestListener/SessionCheckCookieListener.php#L72

To resolve this, you must configure Symfony to trust the reverse proxy headers sent by your Nginx proxy.

Edit the <GLPI_ROOT>/config/config_db.php file and add the following content at the end of the file:

use Symfony\Component\HttpFoundation\Request;

// ... (other code)

$request = Request::createFromGlobals();
// Add this line to trust all proxies (adjust for production as needed)
Request::setTrustedProxies(['127.0.0.1', $request->server->get('REMOTE_ADDR')], Request::HEADER_X_FORWARDED_FOR | Request::HEADER_X_FORWARDED_PROTO | Request::HEADER_X_FORWARDED_PORT);

// If you are sure all requests come through your trusted proxy
// Request::setTrustedProxies([$request->server->get('REMOTE_ADDR')], -1);
It's recommended to replace $request->server->get('REMOTE_ADDR') with the IP address of your NPM (NGINX Proxy Manager).

