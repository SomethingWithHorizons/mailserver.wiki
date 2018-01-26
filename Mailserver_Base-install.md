# Linux
Install the required packages:
```shell
apt install -y mariadb-server postfix dovecot dovecot-lmtpd dovecot-imapd dovecot-pop3d dovecot-sieve dovecot-managesieved postfix-mysql dovecot-mysql 
```
> _NB: If you don't want to support POP3 you can omit the `dovecot-pop3d` package_

# FreeBSD
To have backend support for MySQL we need to compile `postfix` and `dovecot` package from ports
```shell
# install the MySQL server
pkg install mariadb102-server
sysrc mysql_enable="YES"
service mysql-server start

# fetch, update and extract latest ports
portsnap auto

# select the MYSQL (or other backend you're planning to use) options during the make task
cd /usr/ports/mail/postfix
make config-recursive build install clean
sysrc postfix_enable=YES
service postfix start

cd /usr/ports/mail/dovecot
make config-recursive build install clean
sysrc dovecot_enable=YES
service dovecot start
```

<!-- REFERENCES -->