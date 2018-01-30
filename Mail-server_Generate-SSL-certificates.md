1. Generate self-signed certificate
   ```shell
   openssl req -newkey rsa:4096 -nodes -sha512 -x509 -days 365 -nodes -out /etc/ssl/certs/mailserver.pem -keyout /etc/ssl/private/mailserver.pem

   chmod 640 /etc/ssl/private/mailserver.pem
   ```

2. Edit the file `/etc/dovecot/conf.d/10-ssl.conf` to enable SSL for Dovecot:

   1. set 'SSL' to 'required':
      ```diff
      # Edit the file /etc/dovecot/conf.d/10-ssl.conf
      vi /etc/dovecot/conf.d/10-ssl.conf

      ~~~~ /etc/dovecot/conf.d/10-ssl.conf ~~~~
      IMPORTANT SETTING {
      ...
      -   ssl = no
      +   ssl = required
      ...
      }
      ```
   2. Set the temporary self-signed certificates:
      ```diff
      ~~~~ /etc/dovecot/conf.d/10-ssl.conf ~~~~
      + ssl_cert = </etc/ssl/certs/mailserver.pem
      + ssl_key = </etc/ssl/private/mailserver.pem
      ```

3. Enable SSL for Postfix

   ```shell
   postconf smtpd_tls_security_level=may
   postconf smtpd_tls_auth_only=yes
   postconf smtpd_tls_cert_file=/etc/ssl/certs/mailserver.pem
   postconf smtpd_tls_key_file=/etc/ssl/private/mailserver.pem
   ```