<!-- GOAL ONE-LINER -->
Setup the MariaDB database and its table-structure.

<!-- RATIONALE -->
The database will be used by the SMTP server (Postfix) and IMAP server (Dovecot) to retrieve domain-, user-, and alias information from. Three tables are created: `domains`, `users`, `aliases`, the tables are created in relation to each other as depicted in the UML figure below: 

![image](https://user-images.githubusercontent.com/6718345/35768447-302d2a70-08fc-11e8-855b-6360f7281d45.png)

The created relations are not mandatory for Postfix or Dovecot, but to increase database maintainability. E.g. removing an entry from one table will automatically remove related entries from other tables. 

<!-- NUANCE -->

## Procedure
<!-- NARRATIVE FORM -->

<!-- STEP BY STEP -->
1. Start the MySQL interpretive shell:
   ```shell
   mysql
   ```

2. Create the database:
   ```sql
   CREATE DATABASE `mailserver`;
   ``` 
3. Create the user and authorize user for database access:
   ```sql
   CREATE USER 'mailadmin'@'localhost';
   GRANT ALL ON `mailserver`.* TO 'mailadmin'@'localhost';

   SET PASSWORD FOR 'mailadmin'@'localhost' = PASSWORD('<MYSQL-PASSWORD>');
   ```
   `<MYSQL-PASSWORD>` should be replaced by a stronk password of your choice and correspondingly be substituted throughout the whole guide as such).
   
   :warning: **WARNING:** The password may only contain [alphanumeric][1] characters and not exceed a length of 32 characters!

4. Create the `domains` table:
   ```sql
   CREATE TABLE `mailserver`.`domains` (
     `name` VARCHAR(63) COLLATE utf8_unicode_ci NOT NULL COMMENT 'The name of the domain you want to receive email for',
     PRIMARY KEY (`name`)
   ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
   ```

5. Create the `users` table and relate it to the domain table:
   ```sql
   CREATE TABLE `mailserver`.`users` (
     `username` VARCHAR(190) COLLATE utf8_unicode_ci NOT NULL,
     `domain` VARCHAR(63) COLLATE utf8_unicode_ci NOT NULL,
     `password` VARCHAR(200) COLLATE utf8_unicode_ci NOT NULL,
     `uid` SMALLINT(2) UNSIGNED NOT NULL DEFAULT 5000,
     `gid` SMALLINT(2) UNSIGNED NOT NULL DEFAULT 5000,
     PRIMARY KEY (`username`, `domain`),
     CONSTRAINT `users_domain_domains_name` 
       FOREIGN KEY (`domain`) REFERENCES `domains` (`name`) 
         ON DELETE CASCADE ON UPDATE CASCADE
   ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
   ```

6. Create the `aliases` table and relate it to the domain table:
   ```sql
   CREATE TABLE `mailserver`.`aliases` (
     `id` INT(10) UNSIGNED NOT NULL AUTO_INCREMENT,
     `domain` VARCHAR(63) COLLATE utf8_unicode_ci NOT NULL,
     `source` VARCHAR(253) COLLATE utf8_unicode_ci NOT NULL,
     `destination` VARCHAR(253) COLLATE utf8_unicode_ci NOT NULL,
     PRIMARY KEY (`id`),
     CONSTRAINT `aliases_domain_domains_name` 
       FOREIGN KEY (`domain`) REFERENCES `domains` (`name`) 
         ON DELETE CASCADE ON UPDATE CASCADE
   ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
   ```

7. Exit MariaDB:
   ```sql
   quit
   ```

<!-- REFERENCES -->
[1]:https://en.wikipedia.org/wiki/Alphanumeric