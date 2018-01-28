## GNU/Linux (Debian Stretch)

```shell
# Install the http(web)server with PHP support
apt install -y wget nginx php-fpm
```

## FreeBSD
```shell
# Install the http(web)server
pkg install nginx php72 php72-extensions php72-openssl sqlite3
sysrc nginx_enable="YES"
service nginx start
```

## Rainloop

<!-- REFERENCES -->