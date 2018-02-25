<!-- NOTES 
  - Notes here
-->

<!-- GOAL ONE-LINER -->
Have Amavis check and mark e-mail their spam-score and check for viruses.

<!-- RATIONALE -->
<!-- NUANCE -->

## Procedure
<!-- NARRATIVE FORM -->
  <!--
    Configure `submission` port
  -->

<!-- STEP BY STEP -->

1. Change the hostname of the mailserver to a Fully Qualified Domain Name (FQDN) to let Amavis pass its hostname FQDN check:
   ```shell
   hostnamectl set-hostname mail.<ROOT DOMAIN>
   ```

   > `<ROOT DOMAIN>` should be the domain you have registered (e.g. `example.org`).
   >
   > :bulb: You can check the FQDN setting by issuing: `hostname --fqdn` and checking whether it returns the domain you have registered (e.g. `example.org`).
   >
   > :warning: **WARNING** This step requires you to have executed the steps in [DNS Preparation][1]!


2. Install required packages:
   ```shell
   # required packages
   apt install amavisd-new spamassassin clamav-daemon

   # optional packages for better spam detection 
   apt install libnet-dns-perl libmail-spf-perl pyzor razor

   # optional packages to enable better scanning of attached archive files
   apt install arj bzip2 cabextract cpio file gzip nomarch pax unrar-free unzip zip
   ```

3. Add clamav user to the amavis group and vice versa in order for Clamav to have access to scan files:

   ```shell
   adduser clamav amavis
   adduser amavis clamav
   ```

   > :information_source: The default behaviour of Clamav will fit our needs. A daemon is launched (clamd) and signatures are fetched every day.
   >
   > :bulb: For more Clamav configuration options, check the configuration files in /etc/clamav.

4. Enable Razor and Pyzormust usage:
   ```shell
   su - amavis -c 'razor-admin -create'
   su - amavis -c 'razor-admin -register'
   ```

<!--- !!! Move to Testing !!! -->
 4. Test whether Pyzor works correctly:
      1. Issue: 
         ```shell   
         echo "test" | spamassassin -D pyzor 2>&1 
         ```
      2. Check whether output presented by the previous command includes: `2.0 PYZOR_CHECK            Listed in Pyzor (http://pyzor.sf.net/)`
<!--- END !!! Move to Testing !!! -->

5. Edit `/etc/amavis/conf.d/15-content_filter_mode` to activate spam and antivirus detection in Amavis:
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
5. Edit `/etc/amavis/conf.d/50-user` to prevent bouncing e-mails that are marked as spam, but rather accept them for future processing (e.g. Sieve-filter them to a user client accessible Junk folder):

   ```diff
   # See /usr/share/doc/amavisd-new/ for documentation and examples of
   # the directives you can use in this file
   #
   + $final_banned_destiny     = D_PASS;
   + $final_spam_destiny       = D_PASS;
   ```



5. Restart the services to effectuate the changes:

    ```shell
   service clamav-daemon restart
   service clamav-freshclam restart
   service amavis restart
   ```

6. Instruct Postfix to use Amavis
   ```shell
   postconf -e "content_filter = smtp-amavis:[127.0.0.1]:10024"
   ```

7. Edit `/etc/postfix/master.cf`

   1. Find the `pickup` transport service add the following two lines immediately below it:
      ```diff
      pickup    unix  n       -       y       60      1       pickup
      +  -o content_filter=
      +  -o receive_override_options=no_header_body_checks
      cleanup   unix  n       -       y       -       0       cleanup
      ```

   1. _append_ the following to the _end_ of the file:
      ```diff
      + smtp-amavis     unix    -       -       -       -       2       smtp
      +      -o smtp_data_done_timeout=1200
      +      -o smtp_send_xforward_command=yes
      +      -o disable_dns_lookups=yes
      +      -o max_use=20
      + 
      + 127.0.0.1:10025 inet    n       -       -       -       -       smtpd
      +      -o content_filter=
      +      -o local_recipient_maps=
      +      -o relay_recipient_maps=
      +      -o smtpd_restriction_classes=
      +      -o smtpd_delay_reject=no
      +      -o smtpd_client_restrictions=permit_mynetworks,reject
      +      -o smtpd_helo_restrictions=
      +      -o smtpd_sender_restrictions=
      +      -o smtpd_recipient_restrictions=permit_mynetworks,reject
      +      -o smtpd_data_restrictions=reject_unauth_pipelining
      +      -o smtpd_end_of_data_restrictions=
      +      -o mynetworks=127.0.0.0/8
      +      -o smtpd_error_sleep_time=0
      +      -o smtpd_soft_error_limit=1001
      +      -o smtpd_hard_error_limit=1000
      +      -o smtpd_client_connection_count_limit=0
      +      -o smtpd_client_connection_rate_limit=0
      +      -o receive_override_options=no_header_body_checks,no_unknown_recipient_checks
      ```

3. Restart postfix to effectuate changes

   ```shell
   service postfix restart
   ```

## References
Adapted from the Ubuntu documentation (Community Help Wiki): [PostfixAmavisNew][2]

<!-- REFERENCES -->
[1]:DNS-preparation
[2]:https://help.ubuntu.com/community/PostfixAmavisNew