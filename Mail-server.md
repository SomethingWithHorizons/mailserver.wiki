## Elements
- [Mail client][1]: email reader or, more formally, mail user agent (MUA); computer programs in the category of groupware environments used to access and manage a user's email.
- [MTA][2] ([Postfix][3]): Within Internet message handling services (MHS), a message transfer agent or mail transfer agent (MTA) or mail relay is software that transfers electronic mail messages from one computer to another using a client–server application architecture. An MTA implements both the client (sending) and server (receiving) portions of the Simple Mail Transfer Protocol.
- [MDA][4] ([Dovecot][5]): A mail delivery agent or message delivery agent (MDA) is a computer software component that is responsible for the delivery of e-mail messages to a local recipient's mailbox. Also called an LDA, or local delivery agent.
- [Database][6] ([MariaDB][7]): A database is an organized collection of data. A relational database, more restrictively, is a collection of schemas, tables, queries, reports, views, and other elements. Database designers typically organize the data to model aspects of reality in a way that supports processes requiring information.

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
