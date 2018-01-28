> :wrench: _Explain what data is added and why we are adding it._

```sql
-- Create a test DOMAIN 'example.org'
INSERT INTO `domains` (`name`) VALUES ('example.org');

-- Create a test USER with the password 's3cret!'
INSERT INTO `users` (`username`, `domain`, `password`) VALUES ('john.doe', 'example.org', '{SHA512-CRYPT}$6$rounds=100000$Ten/KASLD0iwdQj0$98XqTwb3qmBJeNUiVnGz/NM6xc/44kbYTjS9hVqtfWCpPeNN8Sc9BZB6tUpKsPaflIJRURslKzWtN178VA9Ls0');

-- Create an ALIAS 'jane.doe@example.org' forwarding to 'john.doe@example.org'
INSERT INTO `aliases` (`domain`, `source`, `destination`) VALUES ('example.org', 'jane.doe@example.org', 'john.doe@example.org');
INSERT INTO `aliases` (`domain`, `source`, `destination`) VALUES ('example.org', '@example.org', 'john.doe@example.org');
```