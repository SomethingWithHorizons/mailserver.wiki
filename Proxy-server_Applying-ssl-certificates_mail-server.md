<!-- GOAL ONE-LINER -->

<!-- RATIONALE -->

<!-- NUANCE -->

## Procedure
<!-- NARRATIVE FORM -->

<!-- STEP BY STEP -->

1. Edit `/etc/dovecot/conf.d/10-ssl.conf` to enable SSL support using the self-signed certificate:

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
   postconf -e "smtpd_tls_cert_file=/etc/ssl/certs/mailserver.pem"
   postconf -e "smtpd_tls_key_file=/etc/ssl/private/mailserver.pem"
   ```
   > `-e` Edit Postifix' main.cf, this ensures that the configuration change is not accidentally interpreted by the shell.

4. Reload the configuration files into Postfix and Dovecot to effectuate the changes: 

   ```shell
   service postfix reload
   service dovecot reload
   ```