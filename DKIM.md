DKIM is an Internet Standard that enables a person or organisation to associate a domain name with an email message. This, in effect, serves as a method of claiming responsibility for a message. At its core, DKIM is powered by asymmetric cryptography. The sender's Mail Transfer Agent (MTA) signs every outgoing message with a private key. The recipient retrieves the public key from the sender's DNS records and verifies if the message body and some of the header fields were not altered since the message signing took place.

1. Install OpenDKIM + Tools:
   ```shell
   apt install opendkim opendkim-tools
   ```

2. Add extra `dkim` table to MySQL:
   ```sql
   CREATE TABLE `mailserver`.`dkim` (
     `domain` VARCHAR(63) COLLATE utf8_unicode_ci NOT NULL,
     `selector` VARCHAR(100) COLLATE utf8_unicode_ci NOT NULL DEFAULT 'mail',
     `public_key` TEXT COLLATE utf8_unicode_ci NOT NULL,
     `private_key` TEXT COLLATE utf8_unicode_ci NOT NULL,
     PRIMARY KEY (`domain`, `selector`),
     CONSTRAINT `dkim_domain_domains_name` 
       FOREIGN KEY (`domain`) REFERENCES `domains` (`name`) 
         ON DELETE CASCADE ON UPDATE CASCADE
   ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
   ```
3. Generate DKIM key:
   ```shell
   # Create and enter random generated tmp directory
   cd $(mktemp -d)
  
   # Generate key
   opendkim-genkey --bits=4096 --selector=mail --domain=example.org --restrict
   ```
