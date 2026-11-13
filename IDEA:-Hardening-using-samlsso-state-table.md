# Hardening GLPI with Fail2Ban & the `samlSSO` State Table

Because `samlSSO` records every SAML handshake transition and client IP inside `glpi_plugin_samlsso_loginstates`, you can pair that table with **Fail2Ban** (or ship it to your SIEM) to detect and block anomalous authentication probing — such as automated scanners repeatedly triggering SAML redirects (`Phase 2`) without ever completing IdP authentication, or repeatedly triggering assertion errors (`Phase 9`).

> [!IMPORTANT]
> **Reverse Proxy Note:** If GLPI sits behind Nginx, Traefik, Caddy, or HAProxy, enable **Requests Proxied** on `samlSSO`'s **Transit** tab first! Otherwise `clientIp` in `glpi_plugin_samlsso_loginstates` will contain your reverse proxy's internal IP instead of the external client's IP, and Fail2Ban could ban your own proxy!

---

## 1. Querying Suspicious Attempts in SQL

In `glpi_plugin_samlsso_loginstates`:
* **`phase = 2` (`PHASE_SAML_ACS`):** Client initiated a SAML `AuthnRequest` (e.g., hammering IdP buttons or probing `?samlIdpId=` / `@domain` inputs) and never completed authentication.
* **`phase = 9` (`PHASE_ERROR`):** Client submitted a malformed, replayed, or cryptographically invalid SAML payload.

Test the detection query in MySQL/MariaDB first to verify that `clientIp` reflects real external client IPs:

```sql
SELECT clientIp, COUNT(*) AS attempts
FROM glpi_plugin_samlsso_loginstates
WHERE (phase = 9 OR (phase > 1 AND phase < 4))
  AND clientIp IS NOT NULL
  AND clientIp != ''
  AND loginTime > (NOW() - INTERVAL 10 MINUTE)
GROUP BY clientIp;
```

---

## 2. Create the Export Script

Create `/usr/local/bin/check_samlsso_bans.sh` and store your read-only DB credentials in a root-only option file (`/etc/glpi-fail2ban-db.cnf`, `chmod 600`) rather than passing `-p` on the process command line:

```ini
# /etc/glpi-fail2ban-db.cnf (chmod 600, owned by root:root)
[client]
host=127.0.0.1
user=glpi_readonly
password=your_readonly_db_password
database=your_glpi_db
```

```bash
#!/usr/bin/env bash
set -euo pipefail

LOG_FILE="/var/log/glpi/samlsso_fail2ban.log"
DB_CNF="/etc/glpi-fail2ban-db.cnf"

mkdir -p "$(dirname "$LOG_FILE")"

# Find client IPs with > 5 failed/abandoned SAML handshakes or assertion errors in the last 5 minutes
QUERY="
SELECT clientIp
FROM glpi_plugin_samlsso_loginstates
WHERE (phase = 9 OR (phase > 1 AND phase < 4))
  AND clientIp IS NOT NULL
  AND clientIp != ''
  AND loginTime > (NOW() - INTERVAL 5 MINUTE)
GROUP BY clientIp
HAVING COUNT(*) > 5;
"

IPS=$(mysql --defaults-extra-file="$DB_CNF" -N -B -e "$QUERY")

for IP in $IPS; do
    echo "$(date '+%Y-%m-%d %H:%M:%S') - Suspicious SAML activity detected from IP: $IP" >> "$LOG_FILE"
done
```

Lock down permissions:
```bash
sudo chmod 600 /etc/glpi-fail2ban-db.cnf
sudo chmod 700 /usr/local/bin/check_samlsso_bans.sh
```

---

## 3. Schedule via Cron

Run the check once per minute from root's crontab (`sudo crontab -e`):

```cron
* * * * * /usr/local/bin/check_samlsso_bans.sh
```

---

## 4. Configure Fail2Ban Filter & Jail

### Create `/etc/fail2ban/filter.d/glpi-saml.conf`:
```ini
[Definition]
failregex = ^.*Suspicious SAML activity detected from IP: <HOST>$
ignoreregex =
```

### Add the jail in `/etc/fail2ban/jail.local`:
```ini
[glpi-saml]
enabled  = true
port     = http,https
filter   = glpi-saml
logpath  = /var/log/glpi/samlsso_fail2ban.log
maxretry = 1
findtime = 600
bantime  = 3600
# Always whitelist localhost and your reverse proxy / office egress IPs!
ignoreip = 127.0.0.1/8 ::1
```

### Reload Fail2Ban:
```bash
sudo systemctl restart fail2ban
sudo fail2ban-client status glpi-saml
```

Have you deployed a variation of this with CrowdSec, Wazuh, Splunk, or Elastic SIEM? Share your experience via a feedback issue on [GitHub](https://github.com/DonutsNL/samlsso/issues)!
