## GNU/Linux (Debian Stretch)

```shell
# Install the http(web)server
apt install -y nginx php-fpm sqlite3 wget
```

## FreeBSD
```shell
# Install the http(web)server
pkg install nginx php72 php72-extensions php72-openssl sqlite3
sysrc nginx_enable="YES"
service nginx start
```

<!-- REFERENCES -->