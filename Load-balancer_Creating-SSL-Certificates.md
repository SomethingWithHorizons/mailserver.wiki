1. Request a certificate for the subdomain `webmail.example.org`, `imap.example.org` and `smtp.example.org`:
    ```shell
    certbot certonly --agree-tos -m <email_address> --webroot --webroot-path=/var/www/letsencrypt --expand \
        -d webmail.example.org -d imap.example.org -d smtp.example.org
    ```
    > Change `<email_address>` with your (personal) e-mail address. This address may be used to notify you in case the SSL certificates are about to expire and action is required (e.g. when auto-renew fails).

2. Create a cronjob to automatically renew SSL certificates:
   The SSL certificates provided by Letsencrypt are valid for about 3 months. This can easily be extended by using the `certbot renew` command on a periodic basis:
    ```shell
    echo "@daily root `which certbot` renew >> /var/log/letsencrypt/renew.log && `which service` nginx reload" >> /etc/crontab
    ```