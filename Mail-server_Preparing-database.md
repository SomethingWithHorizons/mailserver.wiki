> TODO
> - Create database explanation 
> - Database user and permissions
> - Explanation of the tables/structure
> - Example data (which will be used as examples in the rest of the guide)


```sql
CREATE TABLE `domain` (
  `name` VARCHAR(63) COLLATE utf8_unicode_ci NOT NULL,
  PRIMARY KEY (`name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

CREATE TABLE `account` (
  `username` VARCHAR(190) COLLATE utf8_unicode_ci NOT NULL,
  `domain` VARCHAR(63) COLLATE utf8_unicode_ci NOT NULL,
  `password` VARCHAR(72) COLLATE utf8_unicode_ci NOT NULL,
  PRIMARY KEY (`username`, `domain`),
  KEY `account_domain_domain_name` (`domain`),
  CONSTRAINT `account_domain_domain_name` 
    FOREIGN KEY (`domain`) REFERENCES `domain` (`name`) 
      ON DELETE CASCADE 
      ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

CREATE TABLE `alias` (
  `id` INT(10) UNSIGNED NOT NULL AUTO_INCREMENT,
  `domain` VARCHAR(63) COLLATE utf8_unicode_ci NOT NULL,
  `source` VARCHAR(253) COLLATE utf8_unicode_ci NOT NULL,
  `destination` VARCHAR(253) COLLATE utf8_unicode_ci NOT NULL,
  PRIMARY KEY (`id`),
  KEY `alias_domain_domain_name` (`domain`),
  CONSTRAINT `alias_domain_domain_name` 
    FOREIGN KEY (`domain`) REFERENCES `domain` (`name`) 
      ON DELETE CASCADE 
      ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
```