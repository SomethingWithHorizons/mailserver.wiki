1. Request a certificate to be used by the various webinterfaces of the mail server:

   ```shell
   certbot certonly --webroot --webroot-path=/var/www/letsencrypt \
       -d example.org \
       -d imap.example.org \
       -d smtp.example.org \
       -d webmail.example.org
   ```

   1. When asked, enter your personal e-mail address to enable Let's encrypt to communicate with you (about certificate expiration, security issues, etc.).

   2. Accept the Terms of Service of Letsencrypt.

   If successful you'll see the following message:

      > ```
      > IMPORTANT NOTES:
      > - Congratulations! Your certificate and chain have been saved at
      >   /etc/letsencrypt/live/example.org/fullchain.pem. Your
      >   cert will expire on 20xx-mm-dd. To obtain a new or tweaked version
      >   of this certificate in the future, simply run certbot again. To
      >   non-interactively renew *all* of your certificates, run "certbot
      >   renew"
      > - If you like Certbot, please consider supporting our work by:
      >   Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
      >   Donating to EFF:                    https://eff.org/donate-le
      > ```

2. Note the: `/etc/letsencrypt/live/example.org` to use later (the path leading up-to the fullchain.pem file) as presented in the 'success' message.