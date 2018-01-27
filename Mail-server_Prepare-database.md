> :wrench: _Explanation of the tables/structure._
>
> :wrench: _Example data (which will be used as examples in the rest of the guide)._
>
> :wrench: _Better title._

   # Shell

   ```shell
   # Start the MySQL client (no password needed)
   mysql -p
   ```

   # MySQL
   ```sql
   -- Create the database required
   CREATE DATABASE `mailserver`;
   ```

   ```sql
   -- Create the user that can access the database
   CREATE USER 'mailadmin'@'localhost' IDENTIFIED BY '<MYSQL PASSWORD>';

   -- Give mailadmin full access to the mailserver database
   GRANT ALL ON `mailserver`.* TO 'mailadmin'@'localhost';
   ```
> `<MYSQL PASSWORD>` should be replaced by a strong password of your choice.
>
> :information_source: _Throughout the guide, <MYSQL PASSWORD> will be used whenever the password entered here is meant._

   ```sql
   -- Select the `mailserver` as current database
   USE `mailserver`;
   ```

   ```sql
   -- Create the `domain` structure
   CREATE TABLE `domain` (
     `name` VARCHAR(63) COLLATE utf8_unicode_ci NOT NULL COMMENT 'The name of the domain you want to receive email for',
     PRIMARY KEY (`name`)
   ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
   ```

   ```sql
   -- Create the `account` structure
   CREATE TABLE `account` (
     `username` VARCHAR(190) COLLATE utf8_unicode_ci NOT NULL,
     `domain` VARCHAR(63) COLLATE utf8_unicode_ci NOT NULL,
     `password` VARCHAR(72) COLLATE utf8_unicode_ci NOT NULL,
     PRIMARY KEY (`username`, `domain`),
     KEY `account_domain_domain_name` (`domain`),
     CONSTRAINT `account_domain_domain_name` 
       FOREIGN KEY (`domain`) REFERENCES `domain` (`name`) 
         ON DELETE CASCADE ON UPDATE CASCADE
   ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
   ```

   ```sql
   -- Create the `alias` structure
   CREATE TABLE `alias` (
     `id` INT(10) UNSIGNED NOT NULL AUTO_INCREMENT,
     `domain` VARCHAR(63) COLLATE utf8_unicode_ci NOT NULL,
     `source` VARCHAR(253) COLLATE utf8_unicode_ci NOT NULL,
     `destination` VARCHAR(253) COLLATE utf8_unicode_ci NOT NULL,
     PRIMARY KEY (`id`),
     KEY `alias_domain_domain_name` (`domain`),
     CONSTRAINT `alias_domain_domain_name` 
       FOREIGN KEY (`domain`) REFERENCES `domain` (`name`) 
         ON DELETE CASCADE ON UPDATE CASCADE
   ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
   ```