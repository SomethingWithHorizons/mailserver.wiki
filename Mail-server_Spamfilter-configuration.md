1. Change the hostname of the mailserver to a Fully Qualified Domain Name (FQDN) to let Amavis pass its hostname FQDN check:
   ```shell
   hostnamectl set-hostname mail.<ROOT DOMAIN>
   ```

   > `<ROOT DOMAIN>` should be the domain you have registered (e.g. `example.org`).
   >
   > :warning: **WARNING** This step requires you to have executed the steps in [DNS Preparation][1]!
   >
   > :bulb: You can check whether the FQDN is correctly set by issuing: `hostname --fqdn` and check whether it returns the expected value the domain you have registered (e.g. `example.org`)..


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
   su - amavis -c 'razor-admin -create'
   su - amavis -c 'razor-admin -register'
   ```

   1. Test if pyzor works
      > :wrench: _Move to Testing_
      ```shell   
      echo "test" | spamassassin -D pyzor 2>&1 
      ```
      > The expected result includes the following line: 
      > `2.0 PYZOR_CHECK            Listed in Pyzor (http://pyzor.sf.net/)`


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
5. Edit `/etc/amavis/conf.d/50-user` to never bounce spam emails, but rather accept them for processing (e.g. by sieve filtering):

   ```diff
   # See /usr/share/doc/amavisd-new/ for documentation and examples of
   # the directives you can use in this file
   #
   + $final_banned_destiny     = D_PASS;
   + $final_spam_destiny       = D_PASS;
   ```



5. Restart the services:

    ```shell
   service clamav-daemon restart
   service clamav-freshclam restart
   service amavis restart
   ```

6. Tell Postfix to use amavis
   ```shell
   postconf -e "content_filter = smtp-amavis:[127.0.0.1]:10024"
   ```

   1. Edit `/etc/postfix/master.cf` and add the following to the **end** of the file:
      ```diff
      smtp-amavis     unix    -       -       -       -       2       smtp
           -o smtp_data_done_timeout=1200
           -o smtp_send_xforward_command=yes
           -o disable_dns_lookups=yes
           -o max_use=20

      127.0.0.1:10025 inet    n       -       -       -       -       smtpd
           -o content_filter=
           -o local_recipient_maps=
           -o relay_recipient_maps=
           -o smtpd_restriction_classes=
           -o smtpd_delay_reject=no
           -o smtpd_client_restrictions=permit_mynetworks,reject
           -o smtpd_helo_restrictions=
           -o smtpd_sender_restrictions=
           -o smtpd_recipient_restrictions=permit_mynetworks,reject
           -o smtpd_data_restrictions=reject_unauth_pipelining
           -o smtpd_end_of_data_restrictions=
           -o mynetworks=127.0.0.0/8
           -o smtpd_error_sleep_time=0
           -o smtpd_soft_error_limit=1001
           -o smtpd_hard_error_limit=1000
           -o smtpd_client_connection_count_limit=0
           -o smtpd_client_connection_rate_limit=0
           -o receive_override_options=no_header_body_checks,no_unknown_recipient_checks
      ```
   2. Also add the following two lines immediately below the "pickup" transport service in `/etc/postfix/master.cf`:
      ```diff
      pickup    unix  n       -       y       60      1       pickup
      +  -o content_filter=
      +  -o receive_override_options=no_header_body_checks
      cleanup   unix  n       -       y       -       0       cleanup
      ```
   3. Restart postfix to apply changes

      ```shell
      service postfix restart
      ```
<!-- REFERENCES -->
[1]:DNS-preparation
> :link: https://help.ubuntu.com/community/PostfixAmavisNew