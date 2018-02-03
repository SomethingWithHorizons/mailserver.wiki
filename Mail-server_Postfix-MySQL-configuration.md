<!-- NOTES
  - Beter dekkende term voor de essentie van deze procedure (postfix configuratie gebeurd overal / is niet de essentie)
-->

<!-- GOAL ONE-LINER -->
Create a subset of configuration files required for SMTP server (Postfix).

<!-- RATIONALE -->
These configuration files enable Postfix to connect to MySQL in order to retrieve information about valid domains, users and aliases. 

<!-- NUANCE -->

## Procedure
<!-- NARRATIVE FORM -->
<!-- STEP BY STEP -->

1. Create the domain configuration file `/etc/postfix/mysql-virtual-mailbox-domains.cf` 

   ```diff
   + hosts = 127.0.0.1
   + dbname = mailserver
   + user = mailadmin
   + password = <MYSQL PASSWORD>
   + query = SELECT 1 FROM `domains` WHERE `name` = '%s' LIMIT 1;
   ```
   `<MYSQL PASSWORD>` being the password of choice defined during [database preparation][1].

2. Create the user configuration file `/etc/postfix/mysql-virtual-mailbox-maps.cf` 

   ```diff
   + hosts = 127.0.0.1
   + dbname = mailserver
   + user = mailadmin
   + password = <MYSQL PASSWORD>
   + query = SELECT 1 FROM `users` WHERE `username` = '%u' AND `domain` = '%d' LIMIT 1;
   ```
   `<MYSQL PASSWORD>` being the password of choice defined during [database preparation][1].

3. Create the aliases configuration file `/etc/postfix/mysql-virtual-alias-maps.cf`

   ```diff
   + hosts = 127.0.0.1
   + dbname = mailserver
   + user = mailadmin
   + password = <MYSQL PASSWORD>
   + query = SELECT `destination` FROM `aliases` WHERE `source` = '%s';
   ```
   `<MYSQL PASSWORD>` being the password of choice defined during [database preparation][1].

4. Create the email to email configuration file `/etc/postfix/mysql-email2email.cf`

   ```diff
   + hosts = 127.0.0.1
   + dbname = mailserver
   + user = mailadmin
   + password = <MYSQL PASSWORD>
   + query = SELECT '%s' FROM `users` WHERE `username` = '%u' AND `domain` = '%d' LIMIT 1;
   ```
   `<MYSQL PASSWORD>` being the password of choice defined during [database preparation][1].

5. Effectuate the created configuration files in Postfix: 

   ```shell
   postconf -e "virtual_mailbox_domains=mysql:/etc/postfix/mysql-virtual-mailbox-domains.cf"
   postconf -e "virtual_mailbox_maps=mysql:/etc/postfix/mysql-virtual-mailbox-maps.cf"
   postconf -e "virtual_alias_maps=mysql:/etc/postfix/mysql-virtual-alias-maps.cf,mysql:/etc/postfix/mysql-email2email.cf"
   ```

<!-- REFERENCES -->
[1]:Mail-server_Database-preparation