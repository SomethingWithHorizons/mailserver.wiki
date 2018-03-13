1. Create `/etc/nginx/letsencrypt_params`:

   ```diff
   + location ^~ /.well-known {
   +     default_type "text/plain";
   +     root /var/www/letsencrypt;
   + }
   ```

2. Create `/var/www/letsencrypt/.well-known`:

   ```shell
   mkdir -p /var/www/letsencrypt/.well-known
   chown -R www-data:www-data /var/www/letsencrypt
   ````

3. Disable NGINX's default host:
   ```shell
   unlink /etc/nginx/sites-enabled/default
   ````

4. Create a new default vhost `/etc/nginx/sites-enabled/default-http`:
   ```diff
   server {
       listen 80 default_server;

       location ^~ /.well-known {
           default_type "text/plain";
           root /var/www/letsencrypt;
       }

       location / {
           root /var/www/html;
           index index.nginx-debian.html;
       }
   }
   ```

5. Reload NGINX service:
   ```shell
   service nginx reload
   ```
