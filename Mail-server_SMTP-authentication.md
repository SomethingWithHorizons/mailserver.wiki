1. Make Postfix use Dovecot for authentication

   ```shell
   postconf smtpd_sasl_type=dovecot
   postconf smtpd_sasl_path=private/auth
   postconf smtpd_sasl_auth_enable=yes
   ```

2. Enable encryption

   ```shell
   postconf smtpd_tls_security_level=may
   postconf smtpd_tls_auth_only=yes
   postconf smtpd_tls_cert_file=/etc/ssl/certs/ssl-cert-snakeoil.pem
   postconf smtpd_tls_key_file=/etc/ssl/private/ssl-cert-snakeoil.key
   ```

3. Configure `submission` port
   1. Edit `/etc/postfix/master.cf`
      ```shell
      vim /etc/postfix/master.cf
      ```

   2. Add the following config:
      ```s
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
       -o 
smtpd_recipient_restrictions=reject_non_fqdn_recipient,reject_unknown_recipient_domain,permit_sasl_authenticated,reject
      ```