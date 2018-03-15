1. [Introduction (80%)](Home)
   1. [Requirements (90%)](Requirements)
   2. [Network preparation (55%)](Network-preparation)
   3. [System overview (10%)](System-overview)
2. [Containerization (90%)](Containerization-(LXC))

***

1. [Mail server (80%)](Mail-server)
   1. [Package installation (70%)](Mail-server_Package-installation)
   1. [SSL certificate config (70%)](Mail-server_SSL-certificate-configuration)
   2. [Database preparation (80%)](Mail-server_Database-preparation)
      - [Example data import (90%)](Mail-server_Example-data-import)
   4. [Postfix-MySQL config (70%)](Mail-server_Postfix-MySQL-configuration)
      - [Testing (85%)](Mail-server_Postfix-configuration_Testing)
   5. [Dovecot-MySQL config (70%)](Mail-server_Dovecot-MySQL-configuration)
   6. [Dovecot-storage config (60%)](Mail-server_Dovecot-storage-configuration)
      - [Testing - Receiving (70%)](Mail-server_Dovecot-configuration_Testing-Receiving)
   7. [SMTP authentication (60%)](Mail-server_SMTP-authentication)
      - [Testing (10%)](Mail-server_SMTP-authentication_Testing)
   9. [Spamfilter configuration (70%)](Mail-server_Spamfilter-configuration)
      - [Testing (15%)](Mail-server_Spamfilter-configuration_Testing)
   9. [Serverside filtering (80%)](Mail-server_Serverside-filtering)
   10. [SPF records (75%)](Mail-server_SPF-records)
   11. [User Management](User-Management) (55%)
2. [Webmail (55%)](Webmail)
   1. [Package installation (60%)](Webmail_Package-installation)
   2. [Configure webserver (65%)](Webmail_Configure-webserver)
   3. [Configure rainloop (30%)](Webmail_Configure-rainloop)   
3. [Proxy Server (30%)](Proxy-server)
   1. [Package installation (55%)](Proxy-server_Package-installation)
   2. [NGINX configuration (65%)](Proxy-server_Nginx-configuration)
   3. [Creating SSL certificates (60%)](Proxy-server_Ssl-certificates)
   4. Applying SSL certificates
      - [NGINX/Proxyserver (60%)](Proxy-server_Applying-ssl-certificates_Nginx-proxy-server)
      - Mailserver (0%)

***

4. Extras
   - [DKIM signing (30%)](Mail-server_DKIM-signing)
   - DMARC setup (0%)
   - Setting up fail2ban (0%)
   - Client configuration
     1. [Mutt (15%)](Extras_client-configuration_Mutt)
     2. Thunderbird (0%)