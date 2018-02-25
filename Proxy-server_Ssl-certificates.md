1. Request a certificate

   ```shell
   certbot-3.6 certonly --webroot --webroot-path=/var/www/letsencrypt --expand \
        -d imap.example.org \
        -d smtp.example.org \
        -d webmail.example.org
   ```

