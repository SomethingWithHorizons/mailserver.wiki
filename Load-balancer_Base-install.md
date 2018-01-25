# Loadbalancer required packages
The following packages are the required:
- **nginx** serves / manages HTTP(S) requests.
- **certbot** requests and maintains certificates for secure connections.

## Debian derivatives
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