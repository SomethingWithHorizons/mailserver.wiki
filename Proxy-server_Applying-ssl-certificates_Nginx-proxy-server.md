1. Generate a `dhparam.pem` file required to setup SSL connections<!-- EXPLAIN MORE EXACTLY? -->:
   ```shell
   openssl dhparam -out /etc/nginx/dhparam.pem 2048
   ```
   > :bulb: Grab a cup of coffee, this can take a while (how long depends on your CPU power).
   >
   > :information_source: Please see: [dhparam.pem specific information][2] and/or [keyless-ssl details][3].


2. Create `/etc/nginx/ssl_params`:

   ```diff
   + # Path to the PUBLIC and PRIVATE KEYS to enable SSL connections to this server:
   + ssl_certificate /etc/letsencrypt/live/example.org/fullchain.pem;
   + ssl_certificate_key /etc/letsencrypt/live/example.org/privkey.pem;
   +
   + # SSL PROTOCLS TO USE (the ones still considered safe):
   + ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
   + ssl_ciphers EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH;
   +
   + # Specify that server ciphers should be preferred over client ciphers:
   + ssl_prefer_server_ciphers on;
   + ssl_session_cache shared:SSL:10m;
   +
   + # Specify the file with DH parameters for DHE ciphers (made in step 1):
   + ssl_dhparam dhparam.pem;
   ```
<!--   > Replace the path `</etc/letsencrypt/live/imap.example.org>` with the path noted in the last step of [certificate creation][1]. -->

3. Create a new default vhost for HTTPS connections `/etc/nginx/sites-enabled/default-https`:
   ```diff
   + server {
   +     listen 443 ssl http2 default_server;
   +     include ssl_params;
   + 
   +     location / {
   +         root /var/www/html;
   +         index index.nginx-debian.html;
   +     }
   + }
   ```

4. Create a new vhost for webmail `/etc/nginx/sites-enabled/webmail`:
   ```diff
   + server {
   +     listen 80;
   +     include letsencrypt_params;
   + 
   +     server_name webmail.example.org;
   + 
   +     location / {
   +         return 301 https://webmail.example.org;
   +     }
   + }

   + server {
   +     listen 443 ssl http2;
   +     include ssl_params;

   +     server_name webmail.example.org;
   + 
   +     location / {
   +         include proxy_params;
   +         proxy_pass http://<WEBMAIL IP>:80;
   +     }
   + }
   ```

   > Change the `<WEBMAIL IP>` to the IP assigned to your webmail server/container
   >
   > This step can be repeated for every HTTP/HTTPS service you want to host

<!-- Reload settings - or maybe even restart nginx service? -->

<!-- REFERENCES -->
[1]:https://github.com/SomethingWithHorizons/mailserver/wiki/Proxy-server_Ssl-certificates
[2]:https://en.wikipedia.org/wiki/Diffie%E2%80%93Hellman_key_exchange
[3]:https://blog.cloudflare.com/keyless-ssl-the-nitty-gritty-technical-details/