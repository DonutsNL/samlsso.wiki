# With special thanks to @andreaPress for figuring this all out.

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