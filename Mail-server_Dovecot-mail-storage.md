<!-- NOTES 
  - Notes here
-->

<!-- GOAL ONE-LINER -->


<!-- RATIONALE -->
<!-- NUANCE -->

## Procedure
<!-- NARRATIVE FORM -->
Tell Dovecot where to find the maildirs: Create a Dovecot-socket for Postfix to communicate with (i.e. "api"): To instruct Dovecot to have a user account subscribe to a 'Junk' and 'Trash' folder when a user logs in (and create the folders should they not exist yet on the file system):

<!-- STEP BY STEP -->

1. Create user, group and a homedir:
   ```shell
   useradd --create-home --uid 5000 --home-dir /var/vmail vmail
   ```

2. Edit `/etc/dovecot/conf.d/10-mail.conf`:

   ```diff
   mail_location = maildir:%h/Maildir
   ```
   `%h` placeholder to be filled with fetched SQL data (with the lookup mechanism defined in the previous step).

3. Edit `/etc/dovecot/conf.d/10-master.conf`:

   ```diff
   service lmtp {
   +   unix_listener /var/spool/postfix/private/dovecot-lmtp {
   +     mode = 0660
   +     user = postfix
   +     group = postfix
   +   }
   }
   ```

4. Tell postfix to use dovecot-lmtp for delivery: 

   ```shell
   postconf virtual_transport=lmtp:unix:private/dovecot-lmtp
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

<!-- REFERENCES -->
[1]:https://wiki2.dovecot.org/UserDatabase/Prefetch