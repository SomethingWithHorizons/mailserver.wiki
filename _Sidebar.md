1. [Introduction](Home)
   1. [Requirements](Requirements)
   2. [Network preparation](Network-preparation) (55%)
   3. [System overview](System-overview) (10%)
2. [Containerization](Containerization-(LXC))

***
1. [Certs](Certs) (0%)
   1. [Package installation](Certs_Package-installation) (0%)
   2. [Dehydrated config](Certs_Dehydraded-Config)
1. [Mail server](Mail-server)
   1. [Package installation](Mail-server_Package-installation)
   1. [SSL certificate config](Mail-server_SSL-certificate-configuration)
   2. [Database preparation](Mail-server_Database-preparation)
      - [Example data import](Mail-server_Example-data-import)
   4. [Postfix-MySQL config](Mail-server_Postfix-MySQL-configuration)
      - [Testing](Mail-server_Postfix-configuration_Testing)
   5. [Dovecot-MySQL config](Mail-server_Dovecot-MySQL-configuration)
   6. [Dovecot-storage config](Mail-server_Dovecot-storage-configuration)
      - [Testing - Receiving](Mail-server_Dovecot-configuration_Testing-Receiving)
   7. [SMTP authentication](Mail-server_SMTP-authentication)
      - [Testing](Mail-server_SMTP-authentication_Testing) (10%)
   9. [Spamfilter configuration](Mail-server_Spamfilter-configuration)
      - [Testing](Mail-server_Spamfilter-configuration_Testing) (15%)
   9. [Serverside filtering](Mail-server_Serverside-filtering) 
   10. [SPF records](Mail-server_SPF-records) 
   11. [User Management](User-Management) (55%)
2. [Webmail](Webmail) (45%)
   1. [Package installation](Webmail_Package-installation) 
   2. [Configure NGINX](Webmail_Configure-NGINX)
   3. [Configure rainloop](Webmail_Configure-rainloop) 
3. [Proxy Server](Proxy-server) (30%)
   1. [Package installation](Proxy-server_Package-installation) (55%)
   2. [NGINX configuration](Proxy-server_Nginx-configuration) 


<!--
   4. Applying SSL certificates
      - [NGINX/Proxyserver](Proxy-server_Applying-ssl-certificates_Nginx-proxy-server)
      - [Mailserver](Proxy-server_Applying-ssl-certificates_mail-server) (55%)
-->
***

4. Improving mail acceptance
   - [DKIM signing](Mail-server_DKIM-signing) (50%)
   - [DMARC setup](Mail-server_DMARC-setup) (10%)
   - [Acceptance tests](Acceptance-tests) (10%)
5. [Creating PGP keys](PGP-Keys) (0%)
6. Managing the services
   - [Backups](Mail-server_Backups) (10%)
   - Fail2ban (0%)
***

* Mutt
   - [Configuration](Extras_client-configuration_Mutt) (40%)
* Thunderbird
   - [Configuration](Extras_client-configuration_Thunderbird) (40%)
   - Applying PGP keys
* Rainloop
   - [Configuration](Extras_client-configuration_Rainloop)