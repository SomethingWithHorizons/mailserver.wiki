1. [Introduction](Home) (80%)
   1. [Requirements](Requirements) (90%)
   2. [Network preparation](Network-preparation) (55%)
   3. [System overview](System-overview) (10%)
2. [Containerization](Containerization-(LXC)) (90%)

***
1. [Certs](Certs) (0%)
   1. [Package installation](Certs_Package-installation) (0%)
   2. [Dehydrated config](Certs_Dehydraded-Config)

1. [Mail server](Mail-server) (80%)
   1. [Package installation](Mail-server_Package-installation) (70%)
   1. [SSL certificate config](Mail-server_SSL-certificate-configuration) (70%)
   2. [Database preparation](Mail-server_Database-preparation) (80%)
      - [Example data import](Mail-server_Example-data-import) (90%)
   4. [Postfix-MySQL config](Mail-server_Postfix-MySQL-configuration) (70%)
      - [Testing](Mail-server_Postfix-configuration_Testing) (85%)
   5. [Dovecot-MySQL config](Mail-server_Dovecot-MySQL-configuration) (70%)
   6. [Dovecot-storage config](Mail-server_Dovecot-storage-configuration) (60%)
      - [Testing - Receiving](Mail-server_Dovecot-configuration_Testing-Receiving) (70%)
   7. [SMTP authentication](Mail-server_SMTP-authentication) (60%)
      - [Testing](Mail-server_SMTP-authentication_Testing) (10%)
   9. [Spamfilter configuration](Mail-server_Spamfilter-configuration) (70%)
      - [Testing](Mail-server_Spamfilter-configuration_Testing) (15%)
   9. [Serverside filtering](Mail-server_Serverside-filtering) (80%)
   10. [SPF records](Mail-server_SPF-records) (75%)
   11. [User Management](User-Management) (55%)
2. [Webmail](Webmail) (45%)
   1. [Package installation](Webmail_Package-installation) (60%)
   2. [Configure NGINX](Webmail_Configure-NGINX) (65%)
   3. [Configure rainloop](Webmail_Configure-rainloop) (80%)
3. [Proxy Server](Proxy-server) (30%)
   1. [Package installation](Proxy-server_Package-installation) (55%)
   2. [NGINX configuration](Proxy-server_Nginx-configuration) (65%)
   3. [SSL certificates](Proxy-server_Ssl-certificates) (60%)
   4. Applying SSL certificates
      - [NGINX/Proxyserver](Proxy-server_Applying-ssl-certificates_Nginx-proxy-server) (60%)
      - [Mailserver](Proxy-server_Applying-ssl-certificates_mail-server) (55%)

***

4. Mailserver extras
   - [DKIM signing](Mail-server_DKIM-signing) (60%)
   - DMARC setup (0%)
   - Fail2ban (0%)
   - [Backups](Mail-server_Backups) (10%)
5. Mailclient
   - Configuration
     1. [Mutt](Extras_client-configuration_Mutt) (40%)
     2. [Thunderbird](Extras_client-configuration_Thunderbird) (60%)
   - Extras
     - [PGP key](PGP-Keys)
   