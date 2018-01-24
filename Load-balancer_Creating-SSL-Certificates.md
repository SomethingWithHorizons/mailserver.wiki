```shell
certbot certonly --agree-tos -m your.email@domain.tld --webroot --webroot-path=/var/www/letsencrypt --expand \
        -d webmail.example.org -d imap.example.org -d smtp.example.org
```