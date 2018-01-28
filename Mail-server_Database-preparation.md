> :wrench: _Explanation of the tables/structure._
>
> :wrench: _Example data (which will be used as examples in the rest of the guide)._
>
> :wrench: _Better title._

```shell
# Start the MySQL client (no password needed)
mysql -p
```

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
> `<MYSQL PASSWORD>` should be replaced by a stronk password of your choice and correspondingly be substituted throughout the whole guide as such).

```sql
-- Select the `mailserver` as current database
USE `mailserver`;
```

```sql
-- Create the `domains` structure
CREATE TABLE `domains` (
  `name` VARCHAR(63) COLLATE utf8_unicode_ci NOT NULL COMMENT 'The name of the domain you want to receive email for',
  PRIMARY KEY (`name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
```

```sql
-- Create the `users` structure
CREATE TABLE `users` (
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

```sql
-- Create the `aliases` structure
CREATE TABLE `aliases` (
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