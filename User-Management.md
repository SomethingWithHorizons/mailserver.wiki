## Domains
### Add
```sql
INSERT INTO `mailserver`.`domains` 
    SET `name` = 'example.org';
```

### Update
```sql
UPDATE `mailserver`.`domains` 
    SET `name` = 'example.com' WHERE `name` = 'example.org';
```
> :warning: All users addresses will be updated as well. Please check the `aliases` table manually.

### Remove
```sql
DELETE FROM `mailserver`.`domains` 
    WHERE `name` = 'example.org';
```
> :warning: All users and aliases linked to that domain will also be deleted!

### List
```sql
SELECT * FROM `mailserver`.`domains`;
```

## Users
### Add
1. Create a password hash for user
   ```shell
   doveadm pw -s SHA512-CRYPT
   ```
2. Add user to database
   ```sql
   INSERT INTO `mailserver`.`users` 
       SET `domain` = 'example.org', `username` = 'john.doe', `password` = '<generated hash>';
   ```

### Update password
```sql
UPDATE `mailserver`.`users`
    SET `password` = '<generated hash>' WHERE `domain` = 'example.org' AND `username` = 'john.doe';
```

### Remove
```sql
DELETE FROM `mailserver`.`users`
    WHERE `domain` = 'example.org' AND `username` = 'john.doe';
```

### List
```sql
SELECT * FROM `mailserver`.`users`;
```

## Aliases
### Add
```sql
INSERT INTO `mailserver`.`aliases`
    SET `domain` = 'example.org', `source` = 'jane.doe@example.org', `destination` = 'john.doe@example.org';
```

> :information_source: In order to add a [catch all][1] alias:
> ```sql
> INSERT INTO `mailserver`.`aliases`
>    SET `domain` = 'example.org', `source` = '@example.org', `destination` = 'john.doe@example.org';
> ```


### Update
```sql
UPDATE `mailserver`.`aliases` 
    SET `target` = 'john.doe@example.org' WHERE `domain` = 'example.org' AND `source` = 'jane.doe@example.org';
```

### Remove
```sql
DELETE FROM `mailserver`.`aliases`
    WHERE `domain` = 'example.org' AND `source` = 'jane.doe@example.org';
```

### List
```sql
SELECT * FROM `mailserver`.`aliases`;
```

<!-- REFERENCES -->
[1]:https://en.wikipedia.org/wiki/Catch-all