> :warning: _Only available for the *x86/amd64* architecture. Please use [Spamassassin][1] if you're on a different architecture._

```shell
postconf smtpd_milters=inet:127.0.0.1:11332
postconf non_smtpd_milters=inet:127.0.0.1:11332
postconf milter_protocol=6
postconf milter_mail_macros="i {mail_addr} {client_addr} {client_name} {auth_authen}"
```

[1]:Mail-server_Spamfilter-configuration_Spamassassin