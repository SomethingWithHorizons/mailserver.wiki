## System overview

![mail shizzles](https://user-images.githubusercontent.com/6718345/36928936-e136dc78-1e8a-11e8-9568-ebf1b001ea37.png)

<!-- [mail overview](https://user-images.githubusercontent.com/6719775/36924930-de32c222-1e70-11e8-8294-06ccb425dd72.png) -->

## System components
- [Mail client][1]: is an email reader or, more formally, a 'mail user agent' (MUA). It is used by system users to access and manage their email.
- [MTA][2] ([Postfix][3]): is an email relay or, more formally, a 'mail transfer agent' (MTA). It is used in the system to transfer email messages from one computer to another.
- [MDA][4] ([Dovecot][5]): is a "postman" or, more formally, a 'mail delivery agent' (MDA). It is used in the system to deliver/retrieve emails to/from a local recipient's mailbox.
- [Database][6] ([MariaDB][7]): is a place to store information organized in schemas, tables, queries, reports, views, and other elements. It us used in the system to store user data.
- [Mail filter][8] ([Sieve][9]): is an email processor. It is used in the system to automatically organize e-mails according to specified (user set) criteria.
- [Content control][10] ([AMaViS)][11]: is the interface between the MTA and content filter engines. It is used in the system to either block suspicious emails or mark them with a spam score.
- [Virus scanner][12] ([ClamAV][13]): is a malicious software detector. It is used in the system to detect trojans, viruses, malware & other threats.
- [Spam filter][14] ([Spamassasin][15]): is a system to separate worthless (often undesired/bulk) emails from the valuable ones. It is used in the system to score emails on its undesirability.
- [TLS/SSL][16] ([Certificates][17]): are Transport Layer Security (TLS) / Secure Sockets Layer (SSL) cryptographic protocols. They are used by the system to provide network communications security.
- [Mailbox][18] ([directories][19]): storage. It is used in the system as the destination to which email messages are delivered (the equivalent of a letter box in the physical postal system).

# :information_source: This guide uses only ['free and open source software' (FOSS)][20]!

## Communication protocols
- TCP
- Socket
- SQL
- IMAP
- LMTP

## Proces
Sending an email from one person to another: John Doe (with an email account at example.org) is sending an email to Jane Doe (with an email account at example.info). 

### Example.org side

* The mail client authenticates with the MTA at example.org (via the MDA) to see if John is allowed to send an email from this server. (1)
* Once authorization is established, the mail client sends the email to the MTA of example.org. (2) 
* The MTA of example.org connects to the MTA of example.info and tries to offer the mail. (3)
* Once the MTA of example.org is done sending the email, it is forwarded to the MDA, which uses a mail filter to determine where the mail should be stored, and writes it to file. (4)

### Example.info side

* The MTA of example.info checks whether the mail being received is valid (i.e. addressed to someone the MTA knows). (5) 
* If the address is valid, the mail is checked (6) for viruses (7) and is scored on likelihood of it being spam (8)
* The mail is now send to the MDA (9), using sieve (10) to determine where the mail should be stored.
When Jane opens her mail, her mail client checks for new emails and finds the mail from John, which is then retrieved. (11) 


<!-- REFERENCES -->
[1]:https://en.wikipedia.org/wiki/Email_client
[2]:https://en.wikipedia.org/wiki/Message_transfer_agent
[3]:http://www.postfix.org/
[4]:https://en.wikipedia.org/wiki/Mail_delivery_agent
[5]:https://www.dovecot.org/
[6]:https://en.wikipedia.org/wiki/Database
[7]:https://mariadb.org/
[8]:https://en.wikipedia.org/wiki/Mail_filter
[9]:http://sieve.info/
[10]:https://en.wikipedia.org/wiki/Content-control_software
[11]:https://www.amavis.org/
[12]:https://en.wikipedia.org/wiki/Antivirus_software
[13]:https://www.clamav.net/
[14]:https://en.wikipedia.org/wiki/Spam_assassin
[15]:https://spamassassin.apache.org/
[16]:https://en.wikipedia.org/wiki/Transport_Layer_Security
[17]:https://en.wikipedia.org/wiki/Transport_Layer_Security#Digital_certificates
[18]:https://en.wikipedia.org/wiki/Email_box
[19]:https://en.wikipedia.org/wiki/Directory_(computing)
[20]:https://en.wikipedia.org/wiki/Free_and_open-source_software

