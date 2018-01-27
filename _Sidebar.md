1. [Introduction](Home)
   1. [Requirements](Requirements)
   2. [System overview](System-overview)

***

2. [Platform preparation](Platform-preparation)
    - [LXC creation](LXC-creation)
    - [FreeBSD jail creation](FreeBSD-jail-creation)

***

3. [Mail Server](Mailserver)
   1. [Package installation](Package-installation)
      - [Debian](Mail-server_Required-packages_Debian)
      - [FreeBSD](Mail-server_Required-packages_FreeBSD)
   2. [Prepare database](Mail-server_Prepare-database)
      - [Example data](Mail-server_Create-example-data)
   4. [SMTP configuration](Mail-server_SMTP_configuration)
   5. IMAP/POP3 configuration
   6. SMTP relay authentication
   7. Spamfiltering with rspamd
4. [Webmail](Webmail)
   1. [Required packages](Webmail_Base-install)
   2. Configure webmail client
5. [Proxy Server](Proxy-server) (optional)
   1. [Required packages](Load-balancer_Base-install)
   2. NGINX configuration
6. SSL
   1. Creating SSL certificates
   2. Applying SSL certificates
      - NGINX/Proxyserver
      - Mailserver
7. Extras
   - SPF records
   - DKIM signing
   - DMARC setup
   - Setting up fail2ban