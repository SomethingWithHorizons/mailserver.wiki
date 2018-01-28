## GNU/Linux (Debian Stretch)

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

## FreeBSD
```shell
# Install the http(web)server
pkg install nginx php72 php72-extensions php72-openssl sqlite3
sysrc nginx_enable="YES"
service nginx start
```
```shell
fetch -o /tmp/rainloop.zip https://www.rainloop.net/repository/webmail/rainloop-community-latest.zip
unzip -d /usr/local/www/rainloop /tmp/rainloop.zip
rm /tmp/rainloop.zip

chown -R www:www /usr/local/www/rainloop
```

<!-- REFERENCES -->