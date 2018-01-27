1. Adding required files to let Postfix communicate with MySQL
   ```shell
   cat <<EOT >> /etc/postfix/mysql-virtual-account.cf
   hosts = localhost
   dbname = mailserver
   user = mailserver
   password = YOUR PASSWORD
   query = SELECT 1 FROM `account` WHERE `username` = '%u' AND `domain` = '%d' LIMIT 1;
   EOT
   ```