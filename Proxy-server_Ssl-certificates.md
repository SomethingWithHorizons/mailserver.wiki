1. Request a certificate

   ```shell
   certbot certonly --webroot --webroot-path=/var/www/letsencrypt \
        -d imap.example.org \
        -d smtp.example.org \
        -d webmail.example.org
   ```

