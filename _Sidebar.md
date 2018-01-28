> :wrench: _Error research "Jan 28 20:48:59 mailserver spamass-milter[26016]: Could not retrieve sendmail macro "i"!.  Please add it to confMILTER_MACROS_ENVFROM for better spamassassin results"_

1. [Introduction](Home)
   1. [Requirements](Requirements)
   2. [System overview](System-overview)
2. [Platform preparation](Platform-preparation)
   - [LXC creation](LXC-creation)
   - [FreeBSD jail creation](FreeBSD-jail-creation)

***

4. [Mail server](Mail-server)
   1. [Package installation](Mail-server_Package-installation)
   1. [Create SSL certificates](Mail-server_Create-ssl-certificates)
   2. [Database preparation](Mail-server_Database-preparation)
      - [Example data import](Mail-server_Example-data-import)
   4. [Postfix configuration](Mail-server_SMTP_configuration)
      - [Testing](Mail-server_Postfix-configuration_Testing)
   5. [Dovecot configuration](Mail-server_Dovecot-configuration)
      - [Testing](Mail-server_Dovecot-configuration_Testing)
   6. [SMTP authentication](Mail-server_SMTP-authentication)
   7. [Spamfilter configuration](Mail-server_Spamfilter-configuration)
      - [Testing](Mail-server_Spamfilter-configuration_Testing)
   8. [Network configuration](Network-configuration)

5. [Webmail](Webmail)
   1. [Package installation](Webmail_Package-installation)
   2. [Configure webserver](Webmail_Configure-webserver)
   3. [Configure rainloop](Webmail_Configure-rainloop)   
6. [Proxy Server](Proxy-server) (optional)
   1. [Package installation](Proxy-server_Package-installation)
   2. NGINX configuration
7. [TLS/SSL](TLS-SSL) (optional)
   1. Creating SSL certificates
   2. Applying SSL certificates
      - NGINX/Proxyserver
      - Mailserver
9. Extras (optional)
   - SPF records
   - DKIM signing
   - DMARC setup
   - Setting up fail2ban