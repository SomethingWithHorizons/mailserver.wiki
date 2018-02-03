## Procedure

```shell
# Install the http(web)server with PHP support
apt install -y wget unzip nginx php-fpm php-curl php-dom
```
```shell
wget -O /tmp/rainloop.zip https://www.rainloop.net/repository/webmail/rainloop-community-latest.zip
unzip -d /var/www/rainloop /tmp/rainloop.zip
rm /tmp/rainloop.zip

chown -R www-data:www-data /var/www/rainloop
```

<!-- REFERENCES -->