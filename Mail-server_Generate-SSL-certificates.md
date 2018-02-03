<!-- GOAL ONE-LINER -->
Generate a self-signed SLL certificate and configure the mail server to use it.
 
> :warning: **WARNING:** Using self-signed certificates in _operational_ context is discouraged. These self-signed certificates will therefore be replaced by certificates signed by a trusted-third party at a later stage using this guide.

<!-- RATIONALE -->
An early test SSL certificate is required to be able to test the security configuration settings of the mail server, regarding both the incoming/outgoing e-mail and IMAP connections.

<!-- NUANCE -->


## Procedure
<!-- NARRATIVE FORM -->

<!-- STEP BY STEP -->

1. Generate self-signed certificate:
   ```shell
   # Generate self-signed certificate
   openssl req -newkey rsa:4096 -nodes -sha512 -x509 -days 365 -nodes -out /etc/ssl/certs/mailserver.pem -keyout /etc/ssl/private/mailserver.pem

   chmod 640 /etc/ssl/private/mailserver.pem
   ```

2. Edit `/etc/dovecot/conf.d/10-ssl.conf` to enable SSL for Dovecot:

   1. Set 'SSL' to 'required':
      
      ```diff
      - ssl = no
      + ssl = required
      ```

   2. Set the temporary self-signed certificates:
      ```diff
      + ssl_cert = </etc/ssl/certs/mailserver.pem
      + ssl_key = </etc/ssl/private/mailserver.pem
      ```

3. Enable SSL for Postfix

   ```shell
   postconf -e "smtpd_tls_security_level=may"
   postconf -e "smtpd_tls_auth_only=yes"
   postconf -e "smtpd_tls_cert_file=/etc/ssl/certs/mailserver.pem"
   postconf -e "smtpd_tls_key_file=/etc/ssl/private/mailserver.pem"
   ```
   `-e` explicates the edit to ensure the configuration change is not accidentally interpreted by the shell.