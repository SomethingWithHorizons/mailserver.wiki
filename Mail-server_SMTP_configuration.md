# Configure SMTP
Adding required files to let Postfix communicate with MySQL

> :wrench: _Describe what we are doing here._ 

## MariaDB
   ```shell
   cat <<EOT >> /etc/postfix/mysql-virtual-mailbox-domains.cf
   hosts = localhost
   dbname = mailserver
   user = mailadmin
   password = <MYSQL PASSWORD>
   query = SELECT 1 FROM `domain` WHERE `name` = '%s' LIMIT 1;
   EOT
   ```

   ```shell
   cat <<EOT >> /etc/postfix/mysql-virtual-mailbox-maps.cf
   hosts = localhost
   dbname = mailserver
   user = mailadmin
   password = <MYSQL PASSWORD>
   query = SELECT 1 FROM `account` WHERE `username` = '%u' AND `domain` = '%d' LIMIT 1;
   EOT
   ```

   ```shell
   cat <<EOT >> /etc/postfix/mysql-virtual-alias-maps.cf
   hosts = localhost
   dbname = mailserver
   user = mailadmin
   password = <MYSQL PASSWORD>
   query = SELECT `destination` FROM `alias` WHERE `source` = '%s';
   EOT
   ```

   ```shell
   cat <<EOT >> /etc/postfix/mysql-email2email.cf
   hosts = localhost
   dbname = mailserver
   user = mailadmin
   password = <MYSQL PASSWORD>
   query = SELECT '%s' FROM `account` WHERE `username` = '%u' AND `domain` = '%d' LIMIT 1;
   EOT
   ```