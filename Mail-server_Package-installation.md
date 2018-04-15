<!-- GOAL ONE-LINER -->
Install the packages required for the mail server to perform its task.

<!-- RATIONALE -->
The mail server first and foremost requires an SMTP server to be able to send and receive e-mails. Second it needs a database to store and maintain domains users and their aliases. Finally it an IMAP server is required to provide user clients (Thunderbird,  Rainloop, etc.) access to the e-mails stored on the file-system of the server.

<!-- NUANCE -->
The [FOSS][2] domain offers various package alternatives to choose from. Several popular postfix package exist, as do various [database systems][1] (strictly speaking a database is not even needed, as data could also be stored in plain text-files). As expected, several IMAP server packages are offered in the repositories too.

> :information_source: This guide deploys MariaDB as its database being a fork of MySQL and can as such be used as a drop-in replacement (and/or swapped at will).

## Procedure
<!-- NARRATIVE FORM -->

  <!-- Describe the function of each packages within the whole system -->

<!-- STEP BY STEP -->
1. Change the hostname of the mailserver to a Fully Qualified Domain Name (FQDN) to ensure the hostname is correctly configured by postfix:
   ```shell
   hostnamectl set-hostname <ROOT DOMAIN>
   ```

   > `<ROOT DOMAIN>` should be the domain you have registered (e.g. `example.org`).
   >
   > :bulb: You can check the FQDN setting by issuing: `hostname --fqdn` that should return the domain you have registered (e.g. `example.org`).
   >
   > :warning: **WARNING** This step requires the [DNS Preparation][1] steps to be executed!

2. Install the SIMPLE MAIL TRANSFER PROTOCOL (SMTP) server  <!-- Why each program? -->:

   1. Start the (interactive) installer:
      ```shell
      apt install -y postfix postfix-mysql
      ```
   
   1. Choose `Internet Site`and click `<OK>`: 
   ![image](https://user-images.githubusercontent.com/6719775/36641729-2bf19848-1a35-11e8-914b-6789f9c68d23.png)

   2. Fill in the FQDN of your registered domain per instruction and press `<OK>`:
   ![image](https://user-images.githubusercontent.com/6719775/36641754-8b4016a8-1a35-11e8-8271-60b4b958b336.png)

3. Install all remaining packages (non-interactively) <!-- Why each program? -->:

   ```shell
   # Install OPENSSL to enable communication without eavesdropping
   apt install -y openssl

   # Install the DATABASE server
   apt install -y mariadb-server

   # Install the mail delivery server with LOCAL MAIL TRANSFER PROTOCOL (LMTP), INTERNET MESSAGE ACCESS PROTOCOL (IMAP), MAIL FILTERING, and MySQL DATABASE back-end support
   apt install -y dovecot-core dovecot-lmtpd dovecot-imapd dovecot-sieve dovecot-managesieved dovecot-mysql
   ```
   > :information_source: _For POP3 support: `apt install -y dovecot-pop3d`._


<!-- REFERENCES -->
[1]:Backends
[2]:https://en.wikipedia.org/wiki/Free_and_open-source_software
