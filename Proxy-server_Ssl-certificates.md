1. Request a certificate to be used by the various webinterfaces of the mail server:

   ```shell
   certbot certonly --webroot --webroot-path=/var/www/letsencrypt \
       -d example.org \
       -d imap.example.org \
       -d smtp.example.org \
       -d webmail.example.org
   ```

   1. Enter your personal e-mail (once asked), for Let's encrypt to contact you by.

   2. Accept the Terms of Service of Let's encrypt, to be allowed to use the service.