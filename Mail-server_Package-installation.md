<!-- GOAL ONE-LINER -->
Install the packages required for the mail server to perform its task.

<!-- RATIONALE -->
The mail server first and foremost requires an SMTP server to be able to send and receive e-mails. Second it needs a database to store and maintain domains users and their aliases. Finally it an IMAP server is required to provide user clients (Thunderbird,  Rainloop, etc.) access to the e-mails stored on the file-system of the server.

<!-- NUANCE -->
The [FOSS][2] domain offers various package alternatives to choose from. Several popular postfix package exist, as do various [database systems][1] (strictly speaking a database is not even needed, as data could also be stored in plain text-files). As expected, several IMAP server packages are offered in the repositories too.

> :information_source: This guide deploys MariaDB as its database being a fork of MySQL and can as such be used as a drop-in replacement (and/or swapped at will).

## Procedure
<!-- NARRATIVE FORM -->

  <!-- describe the function of the various packages in the whole system -->

<!-- STEP BY STEP -->
## GNU/Linux (Debian Stretch)
```shell
# Install tooling
apt install -y rsyslog gnupg wget swaks openssl

# Install the SMTP server and its "extensions"
DEBIAN_FRONTEND=noninteractive apt install -y postfix postfix-mysql

# Install the DATABASE server
apt install -y mariadb-server

# Install the IMAP server and its "extensions"
apt install -y dovecot-core dovecot-lmtpd dovecot-imapd dovecot-sieve dovecot-managesieved dovecot-mysql

# Install the spamfilter service
apt install -y spamassassin spamass-milter
```
> `DEBIAN_FRONTEND=noninteractive` suppresses interactive menus in favor of default settings.
>
> :information_source: _For POP3 support: `apt install -y dovecot-pop3d`._

<!-- REFERENCES -->
[1]:Backends
[2]:https://en.wikipedia.org/wiki/Free_and_open-source_software
