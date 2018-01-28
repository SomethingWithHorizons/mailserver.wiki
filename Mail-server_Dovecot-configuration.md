1. Create user, group and a homedir:
   ```shell
   useradd -u 5000 -d /var/vmail vmail
   ```
   > `-u` aka '--uid' to specify a user identification number.
   >
   > `-d` aka '--home-dir' to define the homerdir path.

2. Tell Dovecot to use the SQL-stored passwords instead of system credentials:

   1. Open `/etc/dovecot/conf.d/10-auth.conf` for editing:
      ```shell
      vim /etc/dovecot/conf.d/10-auth.conf
      ```

   2. Disable `auth-system.conf.ext` and enable `auth-sql.conf.ext` by respectively adding and removing the '#' (pound character):
      ```
      #!include auth-system.conf.ext
      !include auth-sql.conf.ext
      ```

3. Toggle [prefetch][1] method to enable lookup of a user and the corresponding password in one command:

   1. Open `/etc/dovecot/conf.d/auth-sql.conf.ext` for editing:

      ```shell
      vim /etc/dovecot/conf.d/auth-sql.conf.ext
      ```

   2. Enable the `prefetech` section by removing the '#' (pound character):

      ```
      userdb {
        driver = prefetch
      }
      ```

4. Inform Dovecot about how to see whether a user exist, and if so to fetch its settings (uid, gid, homedir etc.):

   1. Open `/etc/dovecot/conf.d/auth-sql.conf.ext` for editing:

      ```shell
      vim /etc/dovecot/dovecot-sql.conf.ext
      ```

   2. Add the following lines to the end of the file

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


5. Tell Dovecot where to find the maildirs:

   1. Open `/etc/dovecot/conf.d/10-mail.conf` for editing:

      ```shell
      vim /etc/dovecot/conf.d/10-mail.conf
      ```

   2. Change the `mail_location` parameter to:
      ```
      mail_location = maildir:%h/Maildir
      ```
      > `%h` placeholder to be filled with fetched SQL data (with the lookup mechanism defined in the previous step).

6. Create a Dovecot-socket for Postfix to communicate with (i.e. "api"):

   1. Open `/etc/dovecot/conf.d/10-mail.conf` for editing:

      ```shell
      vim /etc/dovecot/conf.d/10-master.conf
      ```

   2. Add the following block to `service auth { }` section:

      ```
      unix_listener /var/spool/postfix/private/auth {
        mode = 0660
        user = postfix
        group = postfix
      }
      ```

7. To instruct Dovecot to have a user account subscribe to a 'Junk' and 'Trash' folder when a user logs in (and create the folders should they not exist yet on the file system):

   1. Open `/etc/dovecot/conf.d/15-mailboxes.conf` for editing:

      ```shell
      vim /etc/dovecot/conf.d/15-mailboxes.conf
      ```

   2. Add `auto = subscribe` to the `Trash` and `Junk` sections:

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
8. Create a Dovecot-socket for Postfix to communicate with (i.e. "api"):

   1. Open `/etc/dovecot/conf.d/10-master.conf` for editing:

      ```shell
      vim /etc/dovecot/conf.d/10-master.conf
      ```

   2. Replace the `service lmtp { }` section with:
      ```
      service lmtp {
        unix_listener /var/spool/postfix/private/dovecot-lmtp {
          group = postfix
          mode = 0600
          user = postfix
        }
      }
      ```

<!-- REFERENCES -->
[1]:https://wiki2.dovecot.org/UserDatabase/Prefetch