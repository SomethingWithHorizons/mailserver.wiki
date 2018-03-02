<!-- NOTES 
  - Explanation managesieve
-->

<!-- GOAL ONE-LINER -->
Server side filtering with Sieve

<!-- RATIONALE -->
Will move mails with `X-Spam-Status` header, which is added by [spamfilter][1], to `Junk` folder.

<!-- NUANCE -->

## Procedure
<!-- NARRATIVE FORM -->
<!-- STEP BY STEP -->
1. Edit `/etc/dovecot/conf.d/20-lmtp.conf`:

   ```diff
     protocol lmtp {
       # Space separated list of plugins to load (default is global mail_plugins).
   -   #mail_plugins = $mail_plugins
   +   mail_plugins = $mail_plugins sieve
     }
   ```

2. Edit `/etc/dovecot/conf.d/90-sieve.conf`:

   ```diff
     # Identical to sieve_before, only the specified scripts are executed after the
     # user's script (only when keep is still in effect!). Multiple script
     # locations can be specified by appending an increasing number.
     #sieve_after =
     #sieve_after2 =
     #sieve_after2 = (etc...)
   + sieve_after = /etc/dovecot/sieve-after
   ```

3. Create `sieve-after` directory:

   ```shell
   mkdir /etc/dovecot/sieve-after
   ```

4. Create `/etc/dovecot/sieve-after/spam-to-folder.sieve`:

   ```diff
   + require ["fileinto","mailbox"];

   + if header :contains ["X-Spam-Status"] "Yes" {
   +   fileinto :create "Junk";
   +   stop;
   + }
   ```

5. Convert .sieve file to .svbin:

   ```shell
   sievec /etc/dovecot/sieve-after/spam-to-folder.sieve
   ```

6. Restart Dovecot service:

   ```shell
   service dovecot reload
   ```

<!-- REFERENCES -->
[1]:Mail-server_Spamfilter-configuration