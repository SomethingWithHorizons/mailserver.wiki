The envisioned mail server module requires SMTP server (to be able to send and receive e-mails), database (for domain, user and alias management), and IMAP server (to provide user clients with access to the stored e-mail) packages to be installed.

> :information_source: _This guide deploys MariaDB (drop-in replacement for MySQL) as a back-end for postfix and dovecot, but [other back-ends][1] are possible too._

## GNU/Linux (Debian Stretch)
```shell
# Install tooling
apt install -y rsyslog gnupg wget

# Install the SMTP server and its "extensions"
DEBIAN_FRONTEND=noninteractive apt install -y postfix postfix-mysql

# Install the DATABASE server
apt install -y mariadb-server

# Install the IMAP server and its "extensions"
apt install -y dovecot-core dovecot-lmtpd dovecot-imapd dovecot-sieve dovecot-managesieved dovecot-mysql
```

```shell
wget -O- https://rspamd.com/apt-stable/gpg.key | apt-key add -
echo "deb http://rspamd.com/apt-stable/ stretch main" > /etc/apt/sources.list.d/rspamd.list

apt update

apt install -y rspamd
```
> `DEBIAN_FRONTEND=noninteractive` suppresses interactive menus in favor of default settings.
>
> :information_source: _For POP3 support: `apt install -y dovecot-pop3d`._

## FreeBSD

Postfix and Dovecot need to be compiled from ports to have backend support for MySQL.

```shell
# Install the MySQL server
pkg install mariadb102-server
sysrc mysql_enable="YES"
service mysql-server start

# Fetch, update and extract latest ports
portsnap auto

# Select the MYSQL (or other prefered backend) options during the make task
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
[1]:Backends