# Linux
Install the required packages:
```shell
apt install -y nginx certbot
```

# FreeBSD
```shell
pkg install nginx py36-certbot
sysrc nginx_enable="YES"
service nginx start
```

<!-- REFERENCES -->