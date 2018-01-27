1. Adding required files to let Postfix communicate with MySQL
   ```shell
   cat <<EOT >> /etc/postfix/mysql-virtual-domain.cf
   hosts = localhost
   dbname = mailserver
   user = mailserver
   password = YOUR PASSWORD
   query = SELECT 1 FROM `domain` WHERE `name` = '%s' LIMIT 1;
   EOT
   ```

   ```shell
   cat <<EOT >> /etc/postfix/mysql-virtual-account.cf
   hosts = localhost
   dbname = mailserver
   user = mailserver
   password = YOUR PASSWORD
   query = SELECT 1 FROM `account` WHERE `username` = '%u' AND `domain` = '%d' LIMIT 1;
   EOT
   ```

   ```shell
   cat <<EOT >> /etc/postfix/mysql-virtual-alias.cf
   hosts = localhost
   dbname = mailserver
   user = mailserver
   password = YOUR PASSWORD
   query = SELECT `destination` FROM `alias` WHERE `source` = '%s';
   EOT
   ```

   ```shell
   cat <<EOT >> /etc/postfix/mysql-virtual-internal.cf
   hosts = localhost
   dbname = mailserver
   user = mailserver
   password = YOUR PASSWORD
   query = SELECT PRINTF('%%s@%%s', `username`, `domain`) FROM `account` WHERE `username` = '%u' AND `domain` = '%d' LIMIT 1;
   EOT
   ```