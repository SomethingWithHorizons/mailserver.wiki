# Proxy server required packages
The following packages must be installed:
- **nginx** to serve HTTP(S) requests.
- **certbot** to request and maintain certificates to secure connections.

## GNU/Linux (Debian Stretch)
```shell
apt install -y nginx certbot
```

## FreeBSD
```shell
pkg install nginx py36-certbot
sysrc nginx_enable="YES"
service nginx start

# Optional: "cerbot" is used later in the guide instead of "certbot-3.6"
ln /usr/local/bin/certbot-3.6 /usr/local/bin/certbot
```

<!-- REFERENCES -->