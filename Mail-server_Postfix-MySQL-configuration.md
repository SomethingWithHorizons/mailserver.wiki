<!-- NOTES
  - Beter dekkende term voor de essentie van deze procedure (postfix configuratie gebeurd overal / is niet de essentie)
-->

<!-- GOAL ONE-LINER -->
Create a subset of configuration files required for SMTP server (Postfix).

<!-- RATIONALE -->
These configuration files enable Postfix to connect to MySQL to retrieve information about valid domains, users and aliases. 

<!-- NUANCE -->

## Procedure
<!-- NARRATIVE FORM -->
<!-- STEP BY STEP -->

1. Create the domain configuration file `/etc/postfix/mysql-virtual-mailbox-domains.cf` to enable domain existence checks using the database:

   ```diff
   + hosts = 127.0.0.1
   + dbname = mailserver
   + user = mailadmin
   + password = <MYSQL PASSWORD>
   + query = SELECT 1 FROM `domains` WHERE `name` = '%s' LIMIT 1;
   ```
   `<MYSQL PASSWORD>` being the password of choice defined during [database preparation][1].

2. Create the user configuration file `/etc/postfix/mysql-virtual-mailbox-maps.cf` to enable an e-mail address (user@domain) existence checks using the database:

   ```diff
   + hosts = 127.0.0.1
   + dbname = mailserver
   + user = mailadmin
   + password = <MYSQL PASSWORD>
   + query = SELECT 1 FROM `users` WHERE `username` = '%u' AND `domain` = '%d' LIMIT 1;
   ```
   `<MYSQL PASSWORD>` being the password of choice defined during [database preparation][1].

3. Create the aliases configuration file `/etc/postfix/mysql-virtual-alias-maps.cf` to enable alias destination retrieval from the database:

   ```diff
   + hosts = 127.0.0.1
   + dbname = mailserver
   + user = mailadmin
   + password = <MYSQL PASSWORD>
   + query = SELECT `destination` FROM `aliases` WHERE `source` = '%s';
   ```
   `<MYSQL PASSWORD>` being the password of choice defined during [database preparation][1].

4. Create the email to email configuration file `/etc/postfix/mysql-email2email.cf` to enable specific target e-mail address retrieval from the database:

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
   > :information_source: Postfix prefers alias (explicit redirections) over the actual user accounts (simply existing). It therefore always checks the alias table before user table (i.e. if it finds the alias source it will send it to its corresponding destination as was made explicit in the alias table, rather than send it to a user with the same address). Alias rule (reroute) definitions overrule user (endpoint) definitions. Acknowledging that mechanism would make a 'catch all alias' always indeed catch _all_ e-mail (making no exceptions for specific e-mail addresses to be present in the user table). Of course this can be countered to also include the users e-mail addresses as a source and target pf the alias table (next to being present in the user table to begin with), but that would result in tedious user-management. Instead this guide combines the two tables as such that Postfix will deal with them as one (alias) table so the specific users do not have to be added manually but _are_ found when searching for that (combined) table.

<!-- REFERENCES -->
[1]:Mail-server_Database-preparation