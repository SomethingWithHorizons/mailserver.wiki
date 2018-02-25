1. Request a certificate

   ```shell
   certbot certonly --webroot --webroot-path=/var/www/letsencrypt \
        -d imap.example.org \
        -d smtp.example.org \
        -d webmail.example.org
   ```

   1. When asked, enter your personal e-mail address.

   2. Accept the Terms of Service of Letsencrypt.

