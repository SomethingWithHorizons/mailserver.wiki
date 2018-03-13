1. Request a certificate to be used by the various webinterfaces of the mail server:

   ```shell
   certbot certonly --webroot --webroot-path=/var/www/letsencrypt \
       -d imap.example.org \
       -d smtp.example.org \
       -d webmail.example.org
   ```

   1. When asked, enter your personal e-mail address.

   2. Accept the Terms of Service of Letsencrypt.

   3. If successful you'll see the following message, please note the highlighted text (required later):
      > IMPORTANT NOTES:
      >
      > - Congratulations! Your certificate and chain have been saved at
      >
      >   `/etc/letsencrypt/live/imap.example.org`/fullchain.pem. Your cert
      >
      >   will expire on 2018-05-26. To obtain a new or tweaked version of
      >
      >   this certificate in the future, simply run certbot again. To
      >
      >   non-interactively renew *all* of your certificates, run "certbot
      >
      >   renew"
      ```