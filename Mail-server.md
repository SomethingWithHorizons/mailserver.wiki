# System overview
To explain how the mailserver operates, consider the following example where John Doe, with an email account at example.org (johndoe@example.org), sends an email to Jane Doe, with an email account at example.info (janedoe@example.info):

![mail shizzles](https://user-images.githubusercontent.com/6718345/36999751-6a99c934-20c1-11e8-9128-8d881a69e258.png)

*Sending side (example.org)*

1) The mail client offers the email and the users credentials to the MTA.
2) The MTA forwards the credentials to the MDA, which uses the credentials to see whether John is allowed to send emails from this server (i.e. is found in the database) and reports the result back to the MDA.
3) The MTA resolves the "example.info" domain name using DNS to determine the ip-address of the mailserver being targeted.
4) The MTA offers the email to the receiving MTA.
5) The mail client sends the mail to MDA for storage. 


*Receiving side (example.info)*

6) The MTA recieves the mail sent by the sending MTA.
7) The MTA checks whether the mail is addressed to someone the MTA knows (i.e. the user / domain combination is found in the database).
8) The mail is forwarded to the content control system.
9) The content control system executes both a check on malicious content using a virus scanner, and a score check using a spamfilter.
10) The result of the content check is returned to the MTA that writes the info into the email header.
11) The mail is queued to the MDA for processing.
12) The MDA uses a mail filter to determine where the mail should be stored.
13) The MDA writes the mail to the designated location.
14) The mail is delivered to the mail client (upon request of the mail client).

## Subsystems
<!-- ### Software components -->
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

<!--
### Communication protocols
- [SMTP][25]: The Simple Mail Transfer Protocol (SMTP) is an Internet standard for electronic mail (email) transmission.
- [TCP][20]: The Transmission Control Protocol (TCP) is one of the main protocols of the Internet protocol suite.
- [UDP][25]: The User Datagram Protocol (UDP) is one of the core members of the Internet protocol suite.
- [Socket][21]:  Unix domain socket or IPC socket (inter-process communication socket) is a data communications endpoint for exchanging data between processes executing on the same host operating system.
- [SQL][22]: "sequel"; Structured Query Language is a language used in programming and designed for managing data held in a relational database management system (RDBMS).
- [IMAP][23]: the Internet Message Access Protocol (IMAP) is an Internet standard protocol used by e-mail clients to retrieve e-mail messages from a mail server over a TCP/IP connection.
- [LMTP][24]: The Local Mail Transfer Protocol (LMTP) is an extension of the Simple Mail Transfer Protocol (SMTP). It is designed as an alternative to normal SMTP for situations where the receiving side does not have a mail queue, such as a mail storage server acting as a Mail Delivery Agent (MDA).
-->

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
[20]:https://en.wikipedia.org/wiki/Transmission_Control_Protocol
[21]:https://en.wikipedia.org/wiki/Unix_domain_socket
[22]:https://en.wikipedia.org/wiki/SQL
[23]:https://en.wikipedia.org/wiki/Internet_Message_Access_Protocol
[24]:https://en.wikipedia.org/wiki/Local_Mail_Transfer_Protocol
[25]:https://en.wikipedia.org/wiki/User_Datagram_Protocol
[26]:https://en.wikipedia.org/wiki/Simple_Mail_Transfer_Protocol