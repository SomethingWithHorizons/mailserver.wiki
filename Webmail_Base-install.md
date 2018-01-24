# Linux
Install the required packages:
```shell
apt install -y nginx
```

# FreeBSD
```shell
pkg install nginx php72 php72-extensions
sysrc nginx_enable="YES"
service nginx start
```

<!-- REFERENCES -->