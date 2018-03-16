<!-- GOAL ONE-LINER -->
Generate a self-signed SSL certificate and configure the mail server to use it.
 

<!-- RATIONALE -->
An early test SSL certificate is required to be able to test the security configuration settings of the mail server, regarding both the incoming/outgoing e-mail and IMAP connections.

> :warning: **WARNING:** Using self-signed certificates in _operational_ context is discouraged. These self-signed certificates will therefore be replaced by certificates signed by a trusted-third party at a later stage using this guide.

<!-- NUANCE -->


## Procedure
<!-- NARRATIVE FORM -->

<!-- 
Create the self-signed certificate: (asymetrical encryption system therefor requiring two files: private (key) / public (cert)) | change of chmod as security: prevents others users from being able to read the certificate and therefore decrypt mails. | Edit `/etc/dovecot/conf.d/10-ssl.conf` to enable SSL for Dovecot
-->

<!-- STEP BY STEP -->

1. Create the self-signed certificate and corresponding key (accepting all defaults) that will be used later to set up SSL:
   ```shell
   # Generation
   openssl req -newkey rsa:4096 -nodes -sha512 -x509 -days 3650 -nodes -out /etc/ssl/certs/mailserver.pem -keyout /etc/ssl/private/mailserver.pem -subj "/C=UK/ST=Warwickshire/L=Leamington/O=OrgName/OU=IT Department/CN=example.com"

   # Permission change
   chmod 640 /etc/ssl/private/mailserver.pem
   ```

2. Edit `/etc/dovecot/conf.d/10-ssl.conf` to enable SSL support using the self-signed certificate:

   1. Change "SSL" to be "required" to enforce the use of SSL:
      
      ```diff
      # SSL/TLS support: yes, no, required. <doc/wiki/SSL.txt>
      - ssl = no
      + ssl = required
      ```

   2. Designate the ssl certificate that includes the public key which is communicated to clients, and the private key to allow for the actual decryption of client messages:
      ```diff
      # PEM encoded X.509 SSL/TLS certificate and private key. They're opened before
      # dropping root privileges, so keep the key file unreadable by anyone but
      # root. Included doc/mkcert.sh can be used to easily generate self-signed
      # certificate, just make sure to update the domains in dovecot-openssl.cnf
      #ssl_cert = </etc/dovecot/dovecot.pem
      #ssl_key = </etc/dovecot/private/dovecot.pem
      + ssl_cert = </etc/ssl/certs/mailserver.pem
      + ssl_key = </etc/ssl/private/mailserver.pem
      ```

3. Enable SSL for Postfix (the equivalent as for dovecot described above):

   ```shell
   postconf -e "smtpd_tls_security_level=may"
   postconf -e "smtpd_tls_auth_only=yes"
   postconf -e "smtpd_tls_cert_file=/etc/ssl/certs/mailserver.pem"
   postconf -e "smtpd_tls_key_file=/etc/ssl/private/mailserver.pem"
   ```
   > `-e` Edit Postifix' main.cf, this ensures that the configuration change is not accidentally interpreted by the shell.

4. Reload the configuration files into Postfix and Dovecot to effectuate the changes: 

   ```shell
   service postfix reload
   service dovecot reload
   ```