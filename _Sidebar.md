1. [Introduction](Home)
   1. [Requirements](Requirements)
   2. [System overview](System-overview)
2. [Platform preparation](Platform-preparation):
    - [LXC creation](LXC-creation)
    - [FreeBSD jail creation](FreeBSD-jail-creation)
3. [Mail Server](Mailserver):
   1. [Required packages](Mailserver_Base-install)
   2. Preparing database
   3. Postfix configuration
   4. Dovecot configuration
   5. Extra (recommended)
      1. Spamfiltering with rspamd
      2. Setting up SPF records
      3. DKIM signing
4. [Webmail](x):
   1. [Required packages](Webmail_Base-install)
   2. Configure webmail client
5. [Proxy Server](Proxy-server):
   1. [Required packages](Load-balancer_Base-install)
   2. NGINX configuration
6. SSL
   1. Creating SSL certificates
   2. Applying SSL certificates
      - NGINX/Proxyserver
      - Mailserver