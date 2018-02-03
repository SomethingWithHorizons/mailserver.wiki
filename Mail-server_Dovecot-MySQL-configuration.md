<!-- NOTES 
  - Notes here
-->

<!-- GOAL ONE-LINER -->
Create a subset of configuration files required for IMAP server (Dovecot).

These configuration files enable Dovecot to connect to MySQL in order to retrieve information about valid domains, users and aliases.

<!-- RATIONALE -->
<!-- NUANCE -->

## Procedure
<!-- NARRATIVE FORM -->
Tell Dovecot to use the SQL-stored passwords instead of system credentials: Toggle [prefetch][1] method to enable lookup of a user and the corresponding password in one command: Inform Dovecot about how to see whether a user exist, and if so to fetch its settings (uid, gid, homedir etc.):
<!-- STEP BY STEP -->

1. Edit `/etc/dovecot/conf.d/10-auth.conf`:

   ```diff
   -  !include auth-system.conf.ext
   + #!include auth-system.conf.ext
   ```

   ```diff
   - #!include auth-sql.conf.ext
   +  !include auth-sql.conf.ext
   ```

2. Edit `/etc/dovecot/conf.d/auth-sql.conf.ext`:

   ```diff
     # "prefetch" user database means that the passdb already provided the
     # needed information and there's no need to do a separate userdb lookup.
     # <doc/wiki/UserDatabase.Prefetch.txt>
   - #userdb {
   - #  driver = prefetch
   - #}
   +  userdb {
   +    driver = prefetch
   +  }
   ```

3. Append to `/etc/dovecot/dovecot-sql.conf.ext`:

   ```diff
   + default_pass_scheme = SHA512-CRYPT

   + driver = mysql
   + connect = "host=127.0.0.1 dbname=mailserver user=mailadmin password=<MYSQL PASSWORD>"
   + user_query = SELECT CONCAT('/var/vmail/', `domain`, '/', `username`) AS `home`, `uid`, `gid` FROM `users` WHERE `username` = '%n' AND `domain` = '%d' LIMIT 1;

   + password_query = SELECT \
   +         CONCAT(`username`, '@', `domain`) AS `user`, \
   +         `password`, \
   +         CONCAT('/var/vmail/', `domain`, '/', `username`) AS `userdb_home`, \
   +         `uid` AS `userdb_uid`, \
   +         `gid` AS `userdb_gid` \
   +         FROM `users` WHERE `username` = '%n' AND `domain` = '%d' LIMIT 1;
   ```

   `<MYSQL PASSWORD>` being the password of choice defined during [database preparation][2].

4. Restart Dovecot: 

   ```shell
   service dovecot restart
   ```


<!-- REFERENCES -->
[1]:https://wiki2.dovecot.org/UserDatabase/Prefetch
[2]:Mail-server_Database-preparation