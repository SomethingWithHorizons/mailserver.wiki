Adding information, required for Postfix to be able to communicate with MySQL, to configuration files.

> :wrench: _Describe what we are doing here._ 

## Domain existence check
```shell
# Check domain existence
cat << 'EOF' > /etc/postfix/mysql-virtual-mailbox-domains.cf
hosts = 127.0.0.1
dbname = mailserver
user = mailadmin
password = <MYSQL PASSWORD>
query = SELECT 1 FROM `domains` WHERE `name` = '%s' LIMIT 1;
EOF
```
```shell
postconf virtual_mailbox_domains=mysql:/etc/postfix/mysql-virtual-mailbox-domains.cf
```

## User existence check
```shell
cat << 'EOF' > /etc/postfix/mysql-virtual-mailbox-maps.cf
hosts = 127.0.0.1
dbname = mailserver
user = mailadmin
password = <MYSQL PASSWORD>
query = SELECT 1 FROM `users` WHERE `username` = '%u' AND `domain` = '%d' LIMIT 1;
EOF
```
```shell
postconf virtual_mailbox_maps=mysql:/etc/postfix/mysql-virtual-mailbox-maps.cf
```

## Alias check
```shell
cat << 'EOF' > /etc/postfix/mysql-virtual-alias-maps.cf
hosts = 127.0.0.1
dbname = mailserver
user = mailadmin
password = <MYSQL PASSWORD>
query = SELECT `destination` FROM `aliases` WHERE `source` = '%s';
EOF
```
```shell
postconf virtual_alias_maps=mysql:/etc/postfix/mysql-virtual-alias-maps.cf
```

## Catchall
```shell
cat << 'EOF' > /etc/postfix/mysql-email2email.cf
hosts = 127.0.0.1
dbname = mailserver
user = mailadmin
password = <MYSQL PASSWORD>
query = SELECT '%s' FROM `users` WHERE `username` = '%u' AND `domain` = '%d' LIMIT 1;
EOF
```
```shell
postconf virtual_alias_maps=mysql:/etc/postfix/mysql-virtual-alias-maps.cf,mysql:/etc/postfix/mysql-email2email.cf
```