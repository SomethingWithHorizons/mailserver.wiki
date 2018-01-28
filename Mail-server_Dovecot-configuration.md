1. Create user, group and a homedir:
   ```shell
   useradd -m -u 5000 -d /var/vmail vmail
   ```
   > `-m` aka '--create-home' to create the `/var/vmail` directory
   >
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

   1. Open `/etc/dovecot/dovecot-sql.conf.ext` for editing:

      ```shell
      vim /etc/dovecot/dovecot-sql.conf.ext
      ```

   2. Add the following lines to the end of the file

      ```
      default_pass_scheme = SHA512-CRYPT

      driver = mysql
      connect = "host=127.0.0.1 dbname=mailserver user=mailadmin password=<MYSQL PASSWORD>"
      user_query = SELECT CONCAT('/var/vmail/', `domain`, '/', `username`) AS `home`, `uid`, `gid` FROM `users` WHERE `username` = '%n' AND `domain` = '%d' LIMIT 1;

      password_query = SELECT \
              CONCAT(`username`, '@', `domain`) AS `user`, \
              `password`, \
              CONCAT('/var/vmail/', `domain`, '/', `username`) AS `userdb_home`, \
              `uid` AS `userdb_uid`, \
              `gid` AS `userdb_gid` \
              FROM `users` WHERE `username` = '%n' AND `domain` = '%d' LIMIT 1;
      ```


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

   1. Open `/etc/dovecot/conf.d/10-master.conf` for editing:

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

   3. Replace the `service lmtp { }` section with:
      ```
      service lmtp {
        unix_listener /var/spool/postfix/private/dovecot-lmtp {
          mode = 0660
          user = postfix
          group = postfix
        }
      }
      ```
    4. Tell postfix to use dovecot-lmtp for delivery
      ```
      postconf virtual_transport=lmtp:unix:private/dovecot-lmtp
      ```

6. Enable SSL
   1. Open `/etc/dovecot/conf.d/10-ssl.conf` for editing:

      ```shell
      vim /etc/dovecot/conf.d/10-ssl.conf
      ```

   2. Set SSL to `required`:
      ```
      ssl = required
      ```

   3. Set the temporary self-signed certificates
      ```
      ssl_cert = </etc/ssl/certs/ssl-cert-snakeoil.pem
      ssl_key = </etc/ssl/private/ssl-cert-snakeoil.key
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

<!-- REFERENCES -->
[1]:https://wiki2.dovecot.org/UserDatabase/Prefetch