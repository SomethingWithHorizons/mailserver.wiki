```shell
groupadd -g 5000 vmail
useradd -g vmail -u 5000 vmail -d /var/vmail -m

chown -R vmail.vmail /var/vmail
```
***
```shell
vim /etc/dovecot/conf.d/10-auth.conf
```
- Change the following lines:
   ```
   #!include auth-system.conf.ext
   !include auth-sql.conf.ext
   #!include auth-ldap.conf.ext
   #!include auth-passwdfile.conf.ext
   #!include auth-checkpassword.conf.ext
   #!include auth-vpopmail.conf.ext
   #!include auth-static.conf.ext
   ```
***
```shell
vim /etc/dovecot/conf.d/10-mail.conf
```
Update `mail_location` parameter to:
```
mail_location = maildir:%h/Maildir
```
***
```shell
vim /etc/dovecot/conf.d/10-master.conf
```
Add the following block to `service auth { }` section
```
  unix_listener /var/spool/postfix/private/auth {
    mode = 0660
    user = postfix
    group = postfix
  }
```
***
```shell
vim /etc/dovecot/conf.d/15-mailbox.conf
```
Add the following line `auto = subscribe` to the `Trash` and `Junk` sections, this should become something like this:
```
 mailbox Junk {
  auto = subscribe
  special_use = \Junk
 }
 mailbox Trash {
  auto = subscribe
  special_use = \Trash
 }
```
***
```shell
vim /etc/dovecot/dovecot-sql.conf.ext
```
Add the following lines
```
default_pass_scheme = BLF-CRYPT

driver = mysql
connect = host=127.0.0.1 dbname=mailserver user=mailadmin password=<MYSQL PASSWORD>
user_query = SELECT PRINTF('/data/%%s/%%s/%%s', `namespace`, `domain`, `username`) AS `home`, `uid` AS `uid`, `gid` AS `gid` FROM `account` WHERE `username` = '%n' AND `domain` = '%d' LIMIT 1;

password_query = SELECT \
        PRINTF('%%s@%%s', `username`, `domain`) AS `user`, \
        `password` AS `password`, \
        PRINTF('/data/%%s/%%s/%%s', `namespace`, `domain`, `username`) AS `userdb_home`, \
        `uid` AS `userdb_uid`, \
        `gid` AS `userdb_gid`, \
        '%w' as `userdb_plain_pass` \
        FROM `account` WHERE `username` = '%n' AND `domain` = '%d' LIMIT 1;
```