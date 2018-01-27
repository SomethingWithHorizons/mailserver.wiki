# Configure SMTP
Adding required files to let Postfix communicate with MySQL

> :wrench: _Describe what we are doing here._ 

## MySQL
   ```shell
   cat <<EOT >> /etc/postfix/mysql-virtual-mailbox-domains.cf
   hosts = localhost
   dbname = mailserver
   user = mailadmin
   password = <MYSQL PASSWORD>
   query = SELECT 1 FROM `domain` WHERE `name` = '%s' LIMIT 1;
   EOT

   postconf virtual_mailbox_domains=mysql:/etc/postfix/mysql-virtual-mailbox-domains.cf

   # if example data is installed you can verify this with
   postmap -q example.org mysql:/etc/postfix/mysql-virtual-mailbox-domains.cf
   ```

   ```shell
   cat <<EOT >> /etc/postfix/mysql-virtual-mailbox-maps.cf
   hosts = localhost
   dbname = mailserver
   user = mailadmin
   password = <MYSQL PASSWORD>
   query = SELECT 1 FROM `account` WHERE `username` = '%u' AND `domain` = '%d' LIMIT 1;
   EOT

   postconf virtual_mailbox_maps=mysql:/etc/postfix/mysql-virtual-mailbox-maps.cf

   # if example data is installed you can verify this with
   postmap -q john.doe@example.org mysql:/etc/postfix/mysql-virtual-mailbox-maps.cf
   ```

   ```shell
   cat <<EOT >> /etc/postfix/mysql-virtual-alias-maps.cf
   hosts = localhost
   dbname = mailserver
   user = mailadmin
   password = <MYSQL PASSWORD>
   query = SELECT `destination` FROM `alias` WHERE `source` = '%s';
   EOT

   postconf virtual_alias_maps=mysql:/etc/postfix/mysql-virtual-alias-maps.cf

   # if example data is installed you can verify this with
   postmap -q jane.dooe@example.org mysql:/etc/postfix/mysql-virtual-alias-maps.cf
   ```

   ```shell
   cat <<EOT >> /etc/postfix/mysql-email2email.cf
   hosts = localhost
   dbname = mailserver
   user = mailadmin
   password = <MYSQL PASSWORD>
   query = SELECT '%s' FROM `account` WHERE `username` = '%u' AND `domain` = '%d' LIMIT 1;
   EOT

   postconf virtual_alias_maps=mysql:/etc/postfix/mysql-virtual-alias-maps.cf,mysql:/etc/postfix/mysql-email2email.cf

   # if example data is installed you can verify this with
   postmap -q john@example.org mysql:/etc/postfix/mysql-email2email.cf
   ```