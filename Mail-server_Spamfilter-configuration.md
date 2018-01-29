## spamassassin (milter)

## rspamd
```shell
#postconf smtpd_milters=inet:127.0.0.1:11332
#postconf non_smtpd_milters=inet:127.0.0.1:11332
#postconf milter_protocol=6
#postconf milter_mail_macros="i {mail_addr} {client_addr} {client_name} {auth_authen}"
```