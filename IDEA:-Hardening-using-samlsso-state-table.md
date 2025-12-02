An interesting way of further hardening the GLPI instance is to use the state table to find and log malicious or anomalous traffic. Depending on you setup (for instance when using buttons or capturing the loginfields) you might be able to detect malicious or anomalous traffic via the `glpi_plugin_samlsso_loginstates` table. 

This allows you to create a parallel logging script on Linux and use fail2ban to analyze it and automatically block traffic from these sources.

I would be very interested in your feedback and experiences with such setups.

For inspirational purposes here is a potential way you could set this up.

### Find potential problematic attempts ###
Criteria: initiated a samlRequest (phase 2), never reached ACS (missing phase 4) within a given timespan.
```SQL
SELECT userName, count(*) 
FROM glpi_plugin_samlsso_loginstates 
WHERE phase < 4
AND phase > 1 
AND loginTime > NOW() - INTERVAL 10 MINUTE 
GROUP BY userName;```

### Create the Connector Script ###
Create a script `(e.g., /usr/local/bin/check_samlsso_bans.sh)` that runs the query via cron and logs the output.

```BASH
#!/bin/bash
# Path to your GLPI Log directory
LOG_FILE="/var/log/glpi/samlsso_fail2ban.log"

# Database credentials (adjust for your setup)
DB_USER="your_db_user"
DB_PASS="your_db_password"
DB_NAME="your_glpi_db"

# Query: Find IPs with >5 failed attempts (phase < 4) in the last 5 minutes
# Adjust 'glpi_plugin_samlsso_loginstates' to the actual table name
QUERY="SELECT userName FROM glpi_plugin_samlsso_loginstates WHERE phase < 4 AND phase > 1 AND loginTime > (NOW() - INTERVAL 5 MINUTE) GROUP BY userName HAVING count(*) > 5;"

# Execute Query
IPS=$(mysql -u"$DB_USER" -p"$DB_PASS" "$DB_NAME" -N -e "$QUERY")

# Loop through IPs and log them if they exist
for IP in $IPS; do
    # Check if we already logged this IP recently to avoid spamming the log (optional but cleaner)
    # For simplicity, we just log it. Fail2ban handles duplicates well.
    echo "$(date '+%Y-%m-%d %H:%M:%S') - Suspicious SAML activity detected from IP: $IP" >> "$LOG_FILE"
done
```

Make file executable
```BASH
chmod +x /usr/local/bin/check_samlsso_bans.sh
chown www-data:www-data /usr/local/bin/check_samlsso_bans.sh
```

### Schedule the Script (Cron) ###
Add this to your root crontab (crontab -e) to run every minute:

```BASH
crontab -u www-data -e
```

```CRON
* * * * * /usr/local/bin/check_samlsso_bans.sh
```

### Configure Fail2Ban ###
Tell Fail2Ban to watch that log file.

```BASH
sudo vi /etc/fail2ban/filter.d/glpi-saml.conf
```

```INI
[Definition]
failregex = ^.*Suspicious SAML activity detected from IP: <HOST>$
ignoreregex =
```
Create jail file
```BASH
sudo vi /etc/fail2ban/jail.local
```

```INI
[glpi-saml]
enabled  = true
port     = http,https
filter   = glpi-saml
logpath  = /var/log/glpi/saml_fail2ban.log
maxretry = 1
bantime  = 3600
findtime = 600
```

### Restart fail2ban ###
```BASH
sudo systemctl restart Fail2Ban
```



