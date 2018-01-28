```shell
useradd --create-home --user-group --uid 5000 --home-dir /var/vmail vmail
```
> `-m` aka '--create-home' to create a homedir.
>
> `-U` aka '--user-group' to also create a group with the same name.
>
> `-d` aka '--home-dir' to define the homerd.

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
vim /etc/dovecot/conf.d/auth-sql.conf.ext
```
Enable the `prefetech` section
```
userdb {
  driver = prefetch
}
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
vim /etc/dovecot/conf.d/15-mailboxes.conf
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
user_query = SELECT CONCAT('/var/vmail/', `domain`, '/', `username`) AS `home`, 5000 AS `uid`, 5000 AS `gid` FROM `users` WHERE `username` = '%n' AND `domain` = '%d' LIMIT 1;

password_query = SELECT \
        CONCAT(`username`, '@', `domain`) AS `user`, \
        `password` AS `password`, \
        CONCAT('/var/vmail/', `domain`, '/', `username`) AS `userdb_home`, \
        `uid` AS `userdb_uid`, \
        `gid` AS `userdb_gid`, \
        FROM `users` WHERE `username` = '%n' AND `domain` = '%d' LIMIT 1;

iterate_query = SELECT `username` AS `user` FROM `users`;
```
> :exclamation: check if `iterate_query` is required
