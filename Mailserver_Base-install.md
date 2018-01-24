# Linux
Install the required packages:
```shell
apt install -y postfix dovecot dovecot-lmtpd dovecot-imapd dovecot-pop3d dovecot-sieve dovecot-managesieved

# Additional required packages for: SQLite backend
apt install -y sqlite3 postfix-sqlite dovecot-sqlite

# Additional required packages for: MySQL backend
apt install -y mariadb-server postfix-mysql dovecot-mysql 
```
> _NB: If you don't want to support POP3 you can ommit the `dovecot-pop3d` package_

# FreeBSD
To have backend support for SQLite and/or MySQL we need to compile the packages from ports
```shell
# fetch, update and extract latest ports
portsnap auto

# select the SQLITE and/or MYSQL options during the make task
cd /usr/ports/mail/postfix
make config-recursive build install clean
cd /usr/ports/mail/dovecot
make config-recursive build install clean

# Additional required packages for: SQLite backend
pkg install sqlite3

# Additional required packages for: MySQL backend
pkg install mariadb102-server
sysrc mysql_enable="YES"
service mysql-server start
```

<!-- REFERENCES -->