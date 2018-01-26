```sql
CREATE TABLE `domain` (
  `name` varchar(63) COLLATE utf8_unicode_ci NOT NULL,
  PRIMARY KEY (`name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

CREATE TABLE `account` (
  `username` varchar(190) COLLATE utf8_unicode_ci NOT NULL,
  `domain` varchar(63) COLLATE utf8_unicode_ci NOT NULL,
  `password` varchar(72) COLLATE utf8_unicode_ci NOT NULL,
  PRIMARY KEY (`username`,`domain`),
  KEY `account_domain_domain_name` (`domain`),
  CONSTRAINT `account_domain_domain_name` 
    FOREIGN KEY (`domain`) REFERENCES `domain` (`name`) 
      ON DELETE CASCADE 
      ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

CREATE TABLE `alias` (
  `id` int(10) UNSIGNED NOT NULL AUTO_INCREMENT,
  `domain` varchar(63) COLLATE utf8_unicode_ci NOT NULL,
  `source` varchar(253) COLLATE utf8_unicode_ci NOT NULL,
  `destination` varchar(253) COLLATE utf8_unicode_ci NOT NULL,
  PRIMARY KEY (`id`),
  KEY `alias_domain_domain_name` (`domain`),
  CONSTRAINT `alias_domain_domain_name` 
    FOREIGN KEY (`domain`) REFERENCES `domain` (`name`) 
      ON DELETE CASCADE 
      ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
```