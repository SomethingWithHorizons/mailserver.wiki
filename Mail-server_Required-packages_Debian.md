The envisioned mail server module requires SMTP server (to be able to send and receive e-mails), database (for domain, user and alias management), and IMAP server (to provide user clients with access to the stored e-mail) packages to be installed:

## Shell procedure
```shell
DEBIAN_FRONTEND=noninteractive apt install -y postfix postfix-mysql
apt install -y mariadb-server
apt install -y dovecot-core dovecot-lmtpd dovecot-imapd dovecot-sieve dovecot-managesieved dovecot-mysql
```
`DEBIAN_FRONTEND=noninteractive` to suppress interactive menu and accept defaults instead.
> :information_source: _For POP3 support: `apt install -y dovecot-pop3d`._

> :information_source: _MariaDB is a drop-in replacement for MySQL._