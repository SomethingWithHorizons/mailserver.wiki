## Domains
### Add
```
INSERT INTO `domains` SET `name` = 'example.org';
```

### Update
:warning: All users addresses will be updated as well. Please doublecheck the `aliases` table manually.
```
INSERT INTO `domains` SET `name` = 'example.com' WHERE `name` = 'example.org';
```

### Remove
:warning: All users and aliases linked to that domain will also be deleted!
```
DELETE FROM `domains` WHERE `name` = 'example.org';
```

## Users
### Add
1. Create a password hash for user
```shell
doveadm pw -s SHA512-CRYPT
```
2. Add user to database
```
INSERT INTO `users` SET `name` = 'example.org';
```

### Update
```
INSERT INTO `domains` SET `name` = 'example.com' WHERE `name` = 'example.org';
```

### Remove
