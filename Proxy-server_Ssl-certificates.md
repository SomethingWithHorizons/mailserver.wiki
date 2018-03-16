0. Ensure to have a shared location to write certificates to, as such that other systems can read and use them (i.e. by mounting `/etc/letsencrypt` to an external shared location).

1. Request a certificate to be used by the various webinterfaces of the mail server:

   ```shell
   certbot certonly --webroot --webroot-path=/var/www/letsencrypt \
       -d example.org \
       -d imap.example.org \
       -d smtp.example.org \
       -d webmail.example.org
   ```
   > :warning: Replace `example.org` by your domain.

   1. Enter your personal e-mail (once asked), for Let's encrypt to contact you by.

   2. Accept the Terms of Service of Let's encrypt, to be allowed to use the service.

2. Create a cron job to request certificate renewals from Let's encrypt on a daily basis:
   1. Edit the cron table, by issuing:
      ```shell
      crontab -e
      ```
      > :information_source: This opens the default text editor and effectuates the changes upon closing.
   2. Append the cron table with the following line to specify the job:
      ```diff
        # m h  dom mon dow   command
      + @daily /usr/bin/certbot renew --post-hook "service nginx reload"
      ```