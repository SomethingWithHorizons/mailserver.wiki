1. [Introduction](Home)
   1. [Requirements](Requirements)
   2. [System overview](System-overview)

---

2. [Platform preparation](Platform-preparation)
   - [LXC creation](LXC-creation)
   - [FreeBSD jail creation](FreeBSD-jail-creation)

---

3. [Mail server](Mail-server)
   1. [Package installation](Mail-server_Package-installation)
   2. [Database preparation](Mail-server_Database-preparation)
      - [Example data import](Mail-server_Example-data-import)
   4. [Postfix configuration](Mail-server_SMTP_configuration)
   5. [Dovecot configuration](Mail-server_Dovecot-configuration)
   6. SMTP relay authentication
   7. Spamfiltering with rspamd

4. [Webmail](Webmail)
   1. [Required packages](Webmail_Base-install)
   2. Configure webmail client

5. [Proxy Server](Proxy-server) (optional)
   1. [Package installation](Proxy-server_Package-installation)
   2. NGINX configuration

6. [TLS/SSL](TLS-SSL) (optional)
   1. Creating SSL certificates
   2. Applying SSL certificates
      - NGINX/Proxyserver
      - Mailserver

7. Extras (optional)
   - SPF records
   - DKIM signing
   - DMARC setup
   - Setting up fail2ban