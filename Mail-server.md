## System components
- [Mail client][1]: is an email reader or, more formally, a 'mail user agent' (MUA). It is used by the system users to access and manage their email.
- [MTA][2] ([Postfix][3]): is an email relay or, more formally, a 'mail transfer agent' (MTA). It is used in the system to transfer email messages from one computer to another.
- [MDA][4] ([Dovecot][5]): is a "postman" or, more formally, a 'mail delivery agent' (MDA). It is used in the system to deliver/retrieve emails to/from a local recipient's mailbox.
- [Database][6] ([MariaDB][7]): is a place to store information organized in schemas, tables, queries, reports, views, and other elements. It us used in the system to store user data.
- [Mail filter][8] ([Sieve][9]): is an email processor. It is used in the system to automatically organize e-mails according to specified (user set) criteria.
- [Content control][10] ([AMaViS)][11]: determines whether content is blocked. It is used in the system as an interface between the MTA the content filters and either blocks or marks suspicious emails.
- [Virus scanner][12]([ClamAV][13]): is a malicious software detector. It is used in the system as an engine for detecting trojans, viruses, malware & other threats.

- [File system][?]:

> :information_source: The server implemented by executing this tutorial uses only 'free and open source software' (FOSS).

## Communication protocols

- 

![mail shizzles](https://user-images.githubusercontent.com/6718345/36928936-e136dc78-1e8a-11e8-9568-ebf1b001ea37.png)

<!-- [mail overview](https://user-images.githubusercontent.com/6719775/36924930-de32c222-1e70-11e8-8294-06ccb425dd72.png) -->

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
[3]:https://en.wikipedia.org/wiki/Postfix_(software)
[4]:https://en.wikipedia.org/wiki/Mail_delivery_agent
[5]:https://en.wikipedia.org/wiki/Dovecot_%28software%29
[6]:https://en.wikipedia.org/wiki/Database
[7]:https://en.wikipedia.org/wiki/MariaDB
[8]:https://en.wikipedia.org/wiki/Mail_filter
[9]:https://en.wikipedia.org/wiki/Sieve_(mail_filtering_language)
[10]:https://en.wikipedia.org/wiki/Content-control_software
[11]:https://en.wikipedia.org/wiki/Amavis
[12]:https://en.wikipedia.org/wiki/Antivirus_software
[13]:https://www.clamav.net/
[?]:https://en.wikipedia.org/wiki/File_system

