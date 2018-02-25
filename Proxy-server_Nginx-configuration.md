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