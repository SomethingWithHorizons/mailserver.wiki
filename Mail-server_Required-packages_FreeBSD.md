`postfix` and `dovecot` need to be compiled from ports to have backend support for MySQL.

## Shell procedure
```shell
# install the MySQL server
pkg install mariadb102-server
sysrc mysql_enable="YES"
service mysql-server start

# fetch, update and extract latest ports
portsnap auto

# select the MYSQL (or other prefered backend) options during the make task
cd /usr/ports/mail/postfix
make config-recursive build install clean
sysrc postfix_enable=YES
service postfix start

cd /usr/ports/mail/dovecot
make config-recursive build install clean
sysrc dovecot_enable=YES
service dovecot start
```