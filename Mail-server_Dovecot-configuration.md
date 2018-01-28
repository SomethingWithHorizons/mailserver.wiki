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
Add the following config within `service auth { }` section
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