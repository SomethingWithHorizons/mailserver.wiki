1. Append the cron tab (`crontab -e`) with a job to make an SQL dump from the mailserver database to a file in '/var/vmail' on a daily basis:

   ```diff
     # m h  dom mon dow   command
   + @daily mysqldump mailserver > /var/vmail/mailserver.sql
   ```

2. Arrange for `/var/vmail` to be backupped on a regular basis.