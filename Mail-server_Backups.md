Make an SQL dump from the mailserver database and place it in '/var/vmail/' (presuming that is the directory that is backupped):

```shell
mysqldump mailserver > /var/vmail/mailserver.sql
```