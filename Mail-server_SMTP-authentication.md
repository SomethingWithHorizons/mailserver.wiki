<!-- NOTES 
  - Notes here
-->

<!-- GOAL ONE-LINER -->
Configure Postfix to use Dovecot as its authorization mechanism.

<!-- RATIONALE -->
<!-- NUANCE -->

## Procedure
<!-- NARRATIVE FORM -->
  <!--
    Configure `submission` port
  -->

<!-- STEP BY STEP -->

1. Make Postfix use Dovecot for authentication

   ```shell
   postconf smtpd_sasl_type=dovecot
   postconf smtpd_sasl_path=private/auth
   postconf smtpd_sasl_auth_enable=yes
   ```

2. Edit `/etc/postfix/master.cf`:

Add the following configuration settings just below the line that starts with: `#submission`:
      ```
      submission inet n - - - - smtpd
       -o syslog_name=postfix/submission
       -o smtpd_tls_security_level=encrypt
       -o smtpd_sasl_auth_enable=yes
       -o smtpd_sasl_type=dovecot
       -o smtpd_sasl_path=private/auth
       -o smtpd_sasl_security_options=noanonymous
       -o smtpd_sender_login_maps=mysql:/etc/postfix/mysql-email2email.cf,mysql:/etc/postfix/mysql-virtual-alias-maps.cf
       -o smtpd_sender_restrictions=reject_sender_login_mismatch
       -o smtpd_sasl_local_domain=$myhostname
       -o smtpd_client_restrictions=permit_sasl_authenticated,reject
       -o smtpd_recipient_restrictions=reject_non_fqdn_recipient,reject_unknown_recipient_domain,permit_sasl_authenticated,reject
      ```


   ```diff
   service auth {
   +   unix_listener /var/spool/postfix/private/auth {
   +     mode = 0660
   +     user = postfix
   +     group = postfix
   +   }
   }
   ```

3. Restart Dovecot and Postfix: 

   ```shell
   service dovecot restart
   service postfix restart
   ```
