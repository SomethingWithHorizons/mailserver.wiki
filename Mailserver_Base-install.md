# Linux
Install the required packages:
```shell
apt install -y postfix dovecot dovecot-lmtpd dovecot-imapd dovecot-pop3d dovecot-sieve dovecot-managesieved

# Additional required packages for: SQLite backend
apt install -y sqlite3 postfix-sqlite dovecot-sqlite

# Additional required packages for: MySQL backend
apt install -y mariadb-server postfix-mysql dovecot-mysql 
```

# FreeBSD
```shell
pkg install nginx py36-certbot
sysrc nginx_enable="YES"
service nginx start
```

<!-- REFERENCES -->