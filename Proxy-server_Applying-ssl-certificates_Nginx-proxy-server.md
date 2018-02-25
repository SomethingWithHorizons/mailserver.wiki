1. Generate a `dhparam.pem` file:
   ```shell
   openssl dhparam -out /etc/nginx/dhparam.pem 4096
   ```

2. Create `/etc/nginx/ssl_params`:

   ```diff
   ssl_certificate /etc/letsencrypt/live/imap.example.org/fullchain.pem;
   ssl_certificate_key /etc/letsencrypt/live/imap.example.org/privkey.pem;

   ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
   ssl_ciphers EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH;

   ssl_prefer_server_ciphers on;
   ssl_session_cache shared:SSL:10m;

   ssl_dhparam dhparam.pem;
   ```

3. Create a new default vhost for HTTPS connections `/etc/nginx/sites-enabled/default-https`:
   ```diff
   server {
       listen 443 ssl http2 default_server;
       include ssl_params;

       location / {
           root /var/www/html;
           index index.nginx-debian.html;
       }
   }
   ```