## Domains
### Add
```sql
INSERT INTO `domains` SET `name` = 'example.org';
```

### Update
:warning: All users addresses will be updated as well. Please doublecheck the `aliases` table manually.
```sql
UPDATE `domains` SET `name` = 'example.com' WHERE `name` = 'example.org';
```

### Remove
:warning: All users and aliases linked to that domain will also be deleted!
```sql
DELETE FROM `domains` WHERE `name` = 'example.org';
```

## Users
### Add
1. Create a password hash for user
```shell
doveadm pw -s SHA512-CRYPT
```
2. Add user to database
```sql
INSERT INTO `users` SET `domain` = 'example.org', `username` = 'john.doe', `password` = '<generated hash>';
```

### Update password
```sql
UPDATE `mailserver`.`users` SET `password` = '<generated hash>' WHERE `domain` = 'example.org' AND `username` = 'john.doe';
```

### Remove
```sql
DELETE FROM `users` WHERE `domain` = 'example.org' AND `username` = 'john.doe';
```

## Aliases
### Add
```sql
INSERT INTO `aliases` SET `domain` = 'example.org', `source` = 'jane.doe@example.org', `target` = 'john.doe@example.org';
```

### Update
```sql
UPDATE `aliases` SET `target` = 'john.doe@example.org' WHERE `domain` = 'example.org' AND `source` = 'jane.doe@example.org';
```

### Remove
```sql
DELETE FROM `aliases` WHERE `domain` = 'example.org' AND `source` = 'jane.doe@example.org';
```