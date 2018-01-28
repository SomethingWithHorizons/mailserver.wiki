1. Generate self-signed certificate
   ```shell
   openssl req -newkey rsa:4096 -nodes -sha512 -x509 -days 3650 -nodes -out /etc/ssl/certs/mailserver.pem -keyout /etc/ssl/private/mailserver.pem
   ```


2. Enable SSL for Dovecot

   1. Open `/etc/dovecot/conf.d/10-ssl.conf` for editing:

      ```shell
      vim /etc/dovecot/conf.d/10-ssl.conf
      ```

   2. Set SSL to `required`:
      ```
      ssl = required
      ```

   3. Set the temporary self-signed certificates
      ```
      ssl_cert = </etc/ssl/certs/mailserver.pem
      ssl_key = </etc/ssl/private/mailserver.pem
      ```