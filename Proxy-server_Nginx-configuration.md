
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
   + ssl_certificate /etc/certs/example.org/fullchain.pem;
   + ssl_certificate_key /etc/certs/example.org/privkey.pem;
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
   > :warning: Replace `example.org` by your domain (2x).


3.  Edit `/etc/nginx/nginx.conf` to increase [hash-tables][4] size to prepare Nginx for more salient configuration settings than it has space for by default:

    ```diff
    - # server_names_hash_bucket_size 64;
    + server_names_hash_bucket_size 64;
    ```

4. Disable nginx' default vhost so it can be redefined in the next step:
   ```shell
   unlink /etc/nginx/sites-enabled/default
   ````

5. Create a new default vhost `/etc/nginx/sites-enabled/default`:
   ```diff
   + server {
   +
   +    listen 80 default_server;
   +
   +    location / {
   +        root /var/www/html;
   +        index index.nginx-debian.html;
   +    }
   + }
   +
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

6. Create a new vhost for webmail `/etc/nginx/sites-enabled/webmail`:
   ```diff
   + server {
   +     listen 80;
   + 
   +     server_name webmail.example.org;
   + 
   +     location / {
   +         return 301 https://$host$request_uri;
   +     }
   + }
   +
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
   > :warning: Replace `example.org` by your domain (2x).
   >
   > :warning: Replace `<WEBMAIL IP>` to the IP of your webmail server/container/vm.
   >
   > :bulb: Repeate this step for each HTTP/HTTPS service to be hosted.

7. Reload nginx service to have the changes effectuated:
   ```shell
   service nginx reload
   ```
<!-- REFERENCES -->
[1]:https://github.com/SomethingWithHorizons/mailserver/wiki/Proxy-server_Ssl-certificates
[2]:https://en.wikipedia.org/wiki/Diffie%E2%80%93Hellman_key_exchange
[3]:https://blog.cloudflare.com/keyless-ssl-the-nitty-gritty-technical-details/

<!-- REFERENCES -->
[4]:http://nginx.org/en/docs/hash.html