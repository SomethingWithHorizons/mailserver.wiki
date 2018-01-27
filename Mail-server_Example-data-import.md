> :wrench: _Explain what data is added and why we are adding it._

```sql
-- Create a test DOMAIN 'example.org'
INSERT INTO `domain` (`name`) VALUES ('example.org');

-- Create a test ACCOUNT with the password 's3cret!'
INSERT INTO `account` (`username`, `domain`, `password`) VALUES ('john.doe', 'example.org', '{BLF-CRYPT}$2y$10$3cIoO2B9GliHZ46RkGRwuOsXRfTeaGhDIT6m2k30l7ayd55gSVYu2');

-- Create an ALIAS 'jane.doe@example.org' forwarding to 'john.doe@example.org'
INSERT INTO `alias` (`domain`, `source`, `destination`) VALUES ('example.org', 'jane.doe@example.org', 'john.doe@example.org');
```