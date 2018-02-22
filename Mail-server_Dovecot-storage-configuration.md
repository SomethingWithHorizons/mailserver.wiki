<!-- NOTES 
  - Notes here
-->

<!-- GOAL ONE-LINER -->
Configure how dovecot will store the received e-mails.

<!-- RATIONALE -->
<!-- NUANCE -->

## Procedure
<!-- NARRATIVE FORM -->

<!-- STEP BY STEP -->

1. Create user, group and a corresponding homedir to have an entity that can write to the file system:
   ```shell
   useradd --create-home --uid 5000 --home-dir /var/vmail vmail
   ```

2. Edit `/etc/dovecot/conf.d/10-mail.conf` to make Dovecot stop using the default location and use the mail storage dir as defined in the database:

   ```diff
     # See doc/wiki/Variables.txt for full list. Some examples:
     #
     #   mail_location = maildir:~/Maildir
     #   mail_location = mbox:~/mail:INBOX=/var/mail/%u
     #   mail_location = mbox:/var/mail/%d/%1n/%n:INDEX=/var/indexes/%d/%1n/%n
     #
     # <doc/wiki/MailLocation.txt>
     #
   - mail_location = mbox:~/mail:INBOX=/var/mail/%u
   + mail_location = maildir:%h/Maildir
   ```
   `%h` placeholder to be filled with fetched SQL data from the lookup defined in [Dovecot MySQL Configuration][2].

3. Edit `/etc/dovecot/conf.d/10-master.conf`:

   ```diff
     service lmtp {
   -   unix_listener lmtp {
   -     #mode = 0666
   -   }
   +  unix_listener /var/spool/postfix/private/dovecot-lmtp {
   +    mode = 0660
   +    user = postfix
   +    group = postfix
   +  }
   ```

4. Tell postfix to use dovecot-lmtp for delivery: 

   ```shell
   postconf -e "virtual_transport=lmtp:unix:private/dovecot-lmtp"
   ```

7. Edit `/etc/dovecot/conf.d/15-mailboxes.conf`:

   ```diff
   mailbox Junk {
   +  auto = subscribe
      special_use = \Junk
   }
   mailbox Trash {
   +  auto = subscribe
      special_use = \Trash
   }
   ```

8. Restart Dovecot and Postfix: 

   ```shell
   service dovecot restart
   service postfix restart
   ```

<!-- REFERENCES -->
[1]:https://wiki2.dovecot.org/UserDatabase/Prefetch
[2]:Mail-server_Dovecot-MySQL-configuration