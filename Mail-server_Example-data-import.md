> :wrench: _Explain what data is added and why we are adding it._

```sql
-- Create a test DOMAIN 'example.org'
INSERT INTO `domains` (`name`) VALUES ('example.org');

-- Create a test USER with the password 's3cret!'
INSERT INTO `users` (`username`, `domain`, `password`) VALUES ('john.doe', 'example.org', '{BLF-CRYPT}$2y$10$3cIoO2B9GliHZ46RkGRwuOsXRfTeaGhDIT6m2k30l7ayd55gSVYu2');

-- Create an ALIAS 'jane.doe@example.org' forwarding to 'john.doe@example.org'
INSERT INTO `aliases` (`domain`, `source`, `destination`) VALUES ('example.org', 'jane.doe@example.org', 'john.doe@example.org');
INSERT INTO `aliases` (`domain`, `source`, `destination`) VALUES ('example.org', '@example.org', 'john.doe@example.org');
```