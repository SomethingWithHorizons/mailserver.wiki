1. Create `/etc/nginx/letsencrypt_params`:

   ```diff
   location ^~ /.well-known {
       default_type "text/plain";
       root /usr/local/www/letsencrypt;
   }
   ```