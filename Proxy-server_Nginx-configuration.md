1.  Edit `/etc/nginx/nginx.conf` to increase [hash-tables][1] size to prepare Nginx for more salient configuration settings than it has space for by default:

    ```diff
    - # server_names_hash_bucket_size 64;
    + server_names_hash_bucket_size 64;
    ```

2. Disable nginx' default vhost so it can be redefined in the next step:
   ```shell
   unlink /etc/nginx/sites-enabled/default
   ````

3. Create a new default vhost `/etc/nginx/sites-enabled/default-http` to have nginx serve defaults that are configured to be prepared for Let's Encrypt certificate deployment/renewal:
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
   ```

5. Reload nginx service to have the changes effectuated:
   ```shell
   service nginx reload
   ```

<!-- REFERENCES -->
[1]:http://nginx.org/en/docs/hash.html