# Create example data
> :wrench: _Explain the data added and why._

## MariaDB
```sql
INSERT INTO `domain` (`name`) VALUES ('example.org');
INSERT INTO `account` (`username`, `domain`, `password`) VALUES ('john.doe', 'example.org', '{BLF-CRYPT}$2y$10$3cIoO2B9GliHZ46RkGRwuOsXRfTeaGhDIT6m2k30l7ayd55gSVYu2');
INSERT INTO `alias` (`domain`, `source`, `destination`) VALUES ('example.org', 'jane.doe@example.org', 'john.doe@example.org');
```
> Password for `john.doe@example.org` is `s3cret!`.