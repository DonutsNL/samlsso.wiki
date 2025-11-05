If you are running GLPI in a container behind a reverse proxy (like Nginx, Traefik, or Caddy) and users are seeing **"Session Expired"**, **"Invalid CSRF token"**, or are being redirected back to the login page after a successful SAML authentication, your issue is almost certainly a misconfigured session cookie.

This is not a bug in the `samlsso` plugin, but a common environmental misconfiguration.

# The cause is most likely a 'split-brain' proxy problem.
This failure happens when your proxy handles `HTTPS (SSL)` but communicates with the GLPI container over plain `HTTP`. 
1. User's Browser: Connects to `https://glpi.example.com` (Secure HTTPS).
2. Reverse Proxy: Receives the `HTTPS` request, decrypts it (ssl offloading).
3. Container: The proxy forwards the request to the GLPI container as `http://glpi-container` (Insecure HTTP).

As far as PHP and GLPI are concerned, the connection is insecure (`http://`).

## Why this scenario fails
1. When GLPI creates a session, it generates a `Set-Cookie: glpi_session=...` header.
2. Because PHP sees an `http://` connection, it correctly omits the `secure` flag from the cookie.
3. The proxy passes this cookie header (without the `secure` flag) back to the user's browser.
4. The browser, which is on a secure `https://` site, sees a cookie without the `secure` flag and discards it immediately as a security precaution.
5. On the next request (e.g., the redirect back from your SAML provider), the browser has no session cookie to send. GLPI creates a brand new, empty session, and the login fails.

The `samlsso` plugin's installation check actively looks for this problem (`setup.php`) and will warn you about it but this warning might be ommitted during installation by GLPI.

## The solution
You can simply tell PHP to always use secure cookies, regardless of what it thinks the connection is. If you are using a Docker image (like the official glpi-project/glpi image), you can set this with a Docker environment variable:

```yaml
services:
  glpi:
    image: glpi-project/glpi
    environment:
      # This forces the 'Secure' flag on cookies
      - PHP_INI_session__cookie_secure=1
      # This is also recommended for modern browsers
      - PHP_INI_session__cookie_samesite=Lax
```

If you are using a custom Dockerfile or a different setup, just make sure `session.cookie_secure = 1` and `session.cookie_samesite = Lax` are set in your php.ini.