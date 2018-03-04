> :wrench: _Untested; A theoretical instruction set_

DKIM is an Internet Standard that enables a person or organisation to associate a domain name with an email message. This, in effect, serves as a method of claiming responsibility for a message. At its core, DKIM is powered by asymmetric cryptography. The sender's Mail Transfer Agent (MTA) signs every outgoing message with a private key. The recipient retrieves the public key from the sender's DNS records and verifies if the message body and some of the header fields were not altered since the message signing took place.

1. Add following Table to MySQL:
   
   ```sql
   CREATE TABLE `mailserver`.`dkim` (
     `id` INT(10) UNSIGNED NOT NULL auto_increment,
     `domain` VARCHAR(63) COLLATE utf8_unicode_ci NOT NULL,
     `selector` VARCHAR(127) COLLATE utf8_unicode_ci NOT NULL DEFAULT 'mail',
     `private_key` TEXT COLLATE utf8_unicode_ci NOT NULL,
     `public_key` TEXT COLLATE utf8_unicode_ci NOT NULL,
     PRIMARY KEY (`id`),
     INDEX (`domain`),
     UNIQUE (`domain`, `selector`),
     CONSTRAINT `dkim_domain_domains_name` 
       FOREIGN KEY (`domain`) REFERENCES `domains` (`name`) 
         ON DELETE CASCADE ON UPDATE CASCADE
   ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
   ```

1. Install OpenDKIM with MySQL backend support + Tools:

   ```shell
   apt install opendkim opendkim-tools libopendbx1-mysql
   ```

2. Edit `/etc/opendkim.conf`:

   ```diff
     # Sign for example.com with key in /etc/dkimkeys/dkim.key using
     # selector '2007' (e.g. 2007._domainkey.example.com)
     #Domain                 example.com
     #KeyFile                /etc/dkimkeys/dkim.key
     #Selector               2007
   + SigningTable dsn:mysql://mailadmin:<MYSQL PASSWORD>@127.0.0.1/mailserver/table=dkim?keycol=domain?datacol=id
   + KeyTable     dsn:mysql://mailadmin:<MYSQL PASSWORD>@127.0.0.1/mailserver/table=dkim?keycol=id?datacol=domain,selector,private_key
 
     # Socket smtp://localhost
     #
     # ##  Socket socketspec
     # ##
     # ##  Names the socket where this filter should listen for milter connections
     # ##  from the MTA.  Required.  Should be in one of these forms:
     # ##
     # ##  inet:port@address           to listen on a specific interface
     # ##  inet:port                   to listen on all interfaces
     # ##  local:/path/to/socket       to listen on a UNIX domain socket
     #
   - Socket                  local:/var/run/opendkim/opendkim.sock
   + Socket                  inet:8892@localhost
   ```
   `<MYSQL PASSWORD>` being the password of choice defined during [database preparation][1].

3. Create the following files:

   ```shell
   mkdir -p /etc/opendkim
   touch /etc/opendkim/KeyTable /etc/opendkim/SigningTable
   ```

4. Tell postfix to use opendkim: 

   ```shell
   postconf -e "milter_protocol = 2"
   postconf -e "milter_default_action = accept"
   postconf -e "smtpd_milters = inet:localhost:8892"
   postconf -e "non_smtpd_milters = inet:localhost:8892"
   
   # restart postfix
   service postfix restart
   ```

5. Generate DKIM key (this step can be repeated for every domain you own):

   ```shell
   # create storage location of keys
   mkdir -p /etc/opendkim/keys/example.org
   cd /etc/opendkim/keys/example.org

   # generate the actual key
   opendkim-genkey --restrict --bits=4096 --selector=mail --domain=example.org

   # restrict private key to opendkim user/group
   chown opendkim:opendkim mail.private
   ```

6. Append mapping information within `/etc/opendkim/KeyTable`: 

   ```diff
   + mail._domainkey.example.org example.org:mail:/etc/opendkim/keys/example.org/mail.private
   ```

7. Append signing information within `/etc/opendkim/SigningTable`:

    ```diff
   + *@example.org mail._domainkey.example.org
   ```

8. Restart OpenDKIM:
   ```shell
   service opendkim restart
   ```

9. Configure DNS:

   | Domain          | Type | Content               |
   | ----------------|:----:| ---------------------:|
   | mail._domainkey | TXT  | v=DKIM1; h=sha256; k=rsa; s=email; p=MIICIjANB... |

   :information_source: Copy the the text between `( )` of `/etc/opendkim/keys/example.org/mail.txt`. Remove all `"` and whitespaces/linebreaks.

<!--REFERENCES-->
- https://fossies.org/linux/opendkim/opendkim/README.SQL