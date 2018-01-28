## spamassassin (milter)
> :wrench: _Error research:_
>  ```
>  Jan 28 20:48:59 mailserver spamass-milter[26016]: Could not retrieve sendmail macro "i"!.  Please add it to confMILTER_MACROS_ENVFROM for better spamassassin results
>  ```

```shell
postconf smtpd_milters=unix:spamass/spamass.sock
postconf milter_connect_macros="i j {daemon_name} v {if_name} _"
```
1. edit 
   1. Edit `/etc/default/spamassassin`
   ```shell
   vim /etc/default/spamassassin
   ```
   2. Add `-x -u vmail` to `OPTIONS`, resulting:
      ```
      OPTIONS="--create-prefs --max-children 5 --helper-home-dir -x -u vmail"
      ```
   3. Set `CRON` to `1`
      ```
      CRON=1
      ```

2. Start SpamAssassin
   ```shell
   systemctl enable spamassassin
   service spamassassin restart
   service spamass-milter restart
   ```

## rspamd
```shell
#postconf smtpd_milters=inet:127.0.0.1:11332
#postconf non_smtpd_milters=inet:127.0.0.1:11332
#postconf milter_protocol=6
#postconf milter_mail_macros="i {mail_addr} {client_addr} {client_name} {auth_authen}"
```