[Mailserver][1]: Subsystem consists of the following functional components:

![Mailserver overview image Sm0k0ut](https://user-images.githubusercontent.com/6718345/35835134-3d990b14-0ad9-11e8-80b2-d29d8ba0efd2.png)

- [Postfix][2]: Free and open-source mail transfer agent (MTA) that routes and delivers electronic mail.
- [Dovecot][3]: Free and open-source IMAP and POP3 server for Linux/UNIX-like systems, written primarily with security in mind.
- [MariaDB][4]: Community-developed fork of the MySQL relational database management system intended to remain free under the GNU GPL.


## WIP
Sending an email from one person to another: John Doe (with an email account at example.org) is sending an email to Jane Doe (with an email account at example.info). The following flow occurs: 

![mail overview](https://user-images.githubusercontent.com/6719775/36812092-43ef6ff4-1cd0-11e8-911a-ff52adf82b4f.png)

*On the side of example.org*

* The mail client authenticates with the MTA at example.org (via the MDA) to see if John is allowed to send an email from this server. (1)
* Once authorization is established, the mail client sends the email to the MTA of example.org. (2) 
* The MTA of example.org connects to the MTA of example.info and tries to offer the mail. (3)
* Once the MTA of example.org is done sending the email, it is forwarded to the MDA, which uses a mail filter to determine where the mail should be stored, and writes it to file. (4)

*On the side of example.info*
* The MTA of example.info checks whether the mail being received is valid (i.e. addressed to someone the MTA knows). (5) 
* If the address is valid, the mail is checked (6) for viruses (7) and is scored on likelihood of it being spam (8)
* The mail is now send to the MDA (9), using sieve (10) to determine where the mail should be stored.
When Jane opens her mail, her mail client checks for new emails and finds the mail from John, which is then retrieved. (11) 





<!-- REFERENCES -->
[1]:https://en.wikipedia.org/wiki/Email#Servers_and_client_applications
[2]:https://en.wikipedia.org/wiki/Postfix_(software)
[3]:https://en.wikipedia.org/wiki/Dovecot_%28software%29
[4]:https://en.wikipedia.org/wiki/MariaDB