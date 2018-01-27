# GNU/Linux (Debian Stretch)
Install the required packages:
```shell
apt install -y nginx
```

# FreeBSD
```shell
pkg install nginx php72 php72-extensions php72-openssl sqlite3
sysrc nginx_enable="YES"
service nginx start
```

<!-- REFERENCES -->