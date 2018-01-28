1. Create user, group and a homedir:
   ```shell
   useradd -u 5000 -d /var/vmail vmail
   ```
   > `-u` aka '--uid' to specify a user identification number.
   >
   > `-d` aka '--home-dir' to define the homerdir path.

2. Change authentication system from system to SQL stored credentials:

   1. Open the file for editing:
      ```shell
      vim /etc/dovecot/conf.d/10-auth.conf
      ```

   2. Disable `auth-system.conf.ext` and enable `auth-sql.conf.ext`:
      ```
      #!include auth-system.conf.ext
      !include auth-sql.conf.ext
      ```

3. Toggle [prefetch][1] method to enable lookup of a user and the corresponding password in one command:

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


<!-- REFERENCES -->
[1]:https://wiki2.dovecot.org/UserDatabase/Prefetch