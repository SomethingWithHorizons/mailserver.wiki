# Create example data
> :wrench: _Explain the data added and why._

## MariaDB
```sql
-- Create a test domain 'example.org'
INSERT INTO `domain` (`name`) VALUES ('example.org');
```

```sql
-- Create a test account with the password 's3cret!'
INSERT INTO `account` (`username`, `domain`, `password`) VALUES ('john.doe', 'example.org', '{BLF-CRYPT}$2y$10$3cIoO2B9GliHZ46RkGRwuOsXRfTeaGhDIT6m2k30l7ayd55gSVYu2');
```

```sql
-- Create an alias 'jane.doe@example.org' forwarding to 'john.doe@example.org'
INSERT INTO `alias` (`domain`, `source`, `destination`) VALUES ('example.org', 'jane.doe@example.org', 'john.doe@example.org');
```