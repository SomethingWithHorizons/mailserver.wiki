1.  Edit `/etc/nginx/nginx.conf` to increase [hash-tables][1] size to prepare Nginx for more salient configuration settings than it has space for by default:

    ```diff
    - # server_names_hash_bucket_size 64;
    + server_names_hash_bucket_size 64;
    ```

2. Create `/etc/nginx/letsencrypt_params` to include in (future) nginx virtual host configuration files, for each vhost (i.e. "server") that requires an https (i.e. ssl enabled) connection, enabling certificate deployment/renewal:

   ```diff
   + location ^~ /.well-known {
   +     default_type "text/plain";
   +     root /var/www/letsencrypt;
   + }
   ```
   > `.well-known` is the directory to be used by 'Let's Encrypt' (e.g. at http://www.example.org/.well-known/).
   >
   > `default_type "text/plain"` instructs nginx to serve the contents in plain text format.
   >
   > `root /var/www/letsencrypt` intructs nginx to start looking for the dir at the given path.

2. Create `/var/www/letsencrypt/.well-known` and its ownership to 'www-data' to provide nginx with read access to the said directory for Let's encrypt to use later:

   ```shell
   mkdir -p /var/www/letsencrypt/.well-known
   chown -R www-data:www-data /var/www/letsencrypt
   ````

3. Disable nginx' default vhost so it can be redefined in the next step:
   ```shell
   unlink /etc/nginx/sites-enabled/default
   ````

4. Create a new default vhost `/etc/nginx/sites-enabled/default-http` to have nginx serve defaults that are configured to be prepared for Let's Encrypt certificate deployment/renewal:
   ```diff
   + server {
   +
   +    listen 80 default_server;
   +
   +    include letsencrypt_params;
   +
   +    location / {
   +        root /var/www/html;
   +        index index.nginx-debian.html;
   +    }
   + }
   ```

5. Reload nginx service to have the changes effectuated:
   ```shell
   service nginx reload
   ```

<!-- REFERENCES -->
[1]:http://nginx.org/en/docs/hash.html