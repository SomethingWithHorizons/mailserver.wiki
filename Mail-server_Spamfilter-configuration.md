1. Set FQDN hostname (subdomain + rootdomain)
   ```shell
   hostnamectl set-hostname mailserver.example.org
   ```

2. Install required packages for amavisd-new
   ```shell
   # required packages
   apt install amavisd-new spamassassin clamav-daemon

   # optional packages for better spam detection 
   apt install libnet-dns-perl libmail-spf-perl pyzor razor

   # optional packages to enable better scanning of attached archive files
   apt install arj bzip2 cabextract cpio file gzip nomarch pax unrar-free unzip unzoo zip zoo

   # non-free packages
   apt install lha 
   ```

3. Add clamav user to the amavis group and vice versa in order for Clamav to have access to scan files:
   > :bulb: The default behaviour of Clamav will fit our needs. A daemon is launched (clamd) and signatures are fetched every day. For more Clamav configuration options, check the configuration files in /etc/clamav.
   ```shell
   adduser clamav amavis
   adduser amavis clamav
   ```