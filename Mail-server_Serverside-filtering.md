<!-- NOTES 
  - Notes here
-->

<!-- GOAL ONE-LINER -->
Server side filtering with Sieve

<!-- RATIONALE -->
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

<!-- REFERENCES -->