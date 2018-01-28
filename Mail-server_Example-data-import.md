> :wrench: _Explain what data is added and why we are adding it._

```sql
-- Create a test DOMAIN 'example.org'
INSERT INTO `domains` (`name`) VALUES ('example.org');

-- Create a test USER with the password 's3cret!'
INSERT INTO `users` (`username`, `domain`, `password`) VALUES ('john.doe', 'example.org', '{SHA512-CRYPT}$6$RqETLc47s5f4HSYD$Nob4qs5TjkSvZwcVOe0Bkau86MlEzC1GANOpItuO.B8oW13C6LWSN9/gYkL3pkseZfOv9Pt6BwKlYUjyQRLcr0');

-- Create an ALIAS 'jane.doe@example.org' forwarding to 'john.doe@example.org'
INSERT INTO `aliases` (`domain`, `source`, `destination`) VALUES ('example.org', 'jane.doe@example.org', 'john.doe@example.org');
INSERT INTO `aliases` (`domain`, `source`, `destination`) VALUES ('example.org', '@example.org', 'john.doe@example.org');
```