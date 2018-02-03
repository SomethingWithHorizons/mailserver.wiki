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
   apt install arj bzip2 cabextract cpio file gzip nomarch pax unrar-free unzip zip
   ```

3. Add clamav user to the amavis group and vice versa in order for Clamav to have access to scan files:
   > :bulb: The default behaviour of Clamav will fit our needs. A daemon is launched (clamd) and signatures are fetched every day. For more Clamav configuration options, check the configuration files in /etc/clamav.
   ```shell
   adduser clamav amavis
   adduser amavis clamav
   ```

4. The use of razor and pyzormust be enabled by
   ```shell
   su - amavis -s /bin/bash
   razor-admin -create
   razor-admin -register
   ```
   1. Test if pyzor works
      > :wrench: _Move to Testing_
      ```shell   
      echo "test" | spamassassin -D pyzor 2>&1 
      ```

5. Activate spam and antivirus detection in Amavis by editing `/etc/amavis/conf.d/15-content_filter_mode`:
   ```diff
   - #@bypass_virus_checks_maps = (
   - #   \%bypass_virus_checks, \@bypass_virus_checks_acl, \$bypass_virus_checks_re);
   + @bypass_virus_checks_maps = (
   +    \%bypass_virus_checks, \@bypass_virus_checks_acl, \$bypass_virus_checks_re);

   - #@bypass_spam_checks_maps = (
   - #   \%bypass_spam_checks, \@bypass_spam_checks_acl, \$bypass_spam_checks_re);
   + @bypass_spam_checks_maps = (
   +    \%bypass_spam_checks, \@bypass_spam_checks_acl, \$bypass_spam_checks_re);
   ```
   ```shell
   # restart amavis
   service amavis restart
   ```

6. Tell Postfix to use amavis
   ```shell
   postconf -e "content_filter = smtp-amavis:[127.0.0.1]:10024"
   ```