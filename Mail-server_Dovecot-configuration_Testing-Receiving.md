<!-- NOTES 
  - Notes here
-->

<!-- GOAL ONE-LINER -->
Verify whether dovecot has been correctly configured for retrieving mail.

<!-- RATIONALE -->
After configuring dovecot, the mail server should be capable of receiving e-mails. In order to verify the configuration, [swaks][2] is used to mimic an external SMTP server by sending emails. By mimicking an external SMTP server, a variety of happy flow and error flow scenarios can be explicitly tested.


<!-- NUANCE -->
> :warning: **WARNING**: These tests assumes availability of the [test data imported earlier][1]!

## Procedure
<!-- NARRATIVE FORM -->
<!-- STEP BY STEP -->

0. Ensure swaks is installed on the system you are executed the tests from:

   ```shell
   # Clear the mail related log files
   apt install -y swaks
   ```

1. Clear the mail related log files to prevent possible false positive test results later:

   ```shell
   # Clear the mail related log files
   echo " " > /var/log/mail.log
   echo " " > /var/log/mail.err
   echo " " > /var/log/mail.info
   ```

1. Execute the following SMTP protocol tests (`PASSED` reflects correct operation):

   ```shell
   # Configure the ip address being used (to avoid having to retype it every time
   ip=<MAIL SERVER IP>

   # Test whether e-mails to a known user / known domain combination gets accepted
   swaks --to john.doe@example.org --server $ip | grep "250 2.0.0 Ok: queued as" && echo "PASSED" || echo "FAILED"

   # Test whether e-mails to a known user/unknown domain combination get rejected
   swaks --to john.doe@unknowndomain.org --server $ip | grep "454 4.7.1 <john.doe@unknowndomain.org>: Relay access denied" && echo "PASSED" || echo "FAILED"

   # Test whether e-mails addressed to a known, specific, alias get accepted
   swaks --to jane.doe@example.org --server $ip | grep "250 2.0.0 Ok: queued as" && echo "PASSED" || echo "FAILED"

   # Test whether e-mails to a known, catchall alias get accepted
   swaks --to catchall@example.org --server $ip | grep "250 2.0.0 Ok: queued as" && echo "PASSED" || echo "FAILED"
   ```

   `<MAIL SERVER IP>` is local IP address (e.g. 192.168.1.x) of the mail server.
   > :warning: **WARNING**: Don't use localhost (127.0.0.1), as this changes the server feedback!

2. Check the mail.log whether the aliases correctly got processed:

   ```shell
   # Test whether the known, specific, alias correctly got resolved (during step 1 execution)
   grep "to=<john.doe@example.org>, orig_to=<jane.doe@example.org>" /var/log/mail.log && echo "PASSED" || echo "FAILED"

   # Test whether the known catch-all alias correctly got resolved (during step 1 execution)
   grep "to=<jack.doe@example.org>, orig_to=<catchall@example.org>" /var/log/mail.log && echo "PASSED" || echo "FAILED"
   ```

3. Execute the SMTP protocol scenario that cannot be executed having a catch all alias active:

   ```shell
   # Open mysql
   mysql
   ```

   ```mysql 
   -- Remove the catch-all alias from the MySQL database
   use mailserver;
   DELETE FROM aliases WHERE source='@example.org';
   exit;
   ```

   ```shell
   # Configure the ip address being used (to avoid having to retype it every time
   ip=<MAIL SERVER IP>

   # Test whether e-mails to an unknown user / known domain get rejected
   swaks --to unknownuser@example.org --server $ip | grep "550 5.1.1 <unknownuser@example.org>: Recipient address rejected: User unknown in virtual mailbox table" && echo "PASSED" || echo "FAILED"
   ```

   `<MAIL SERVER IP>` is local IP address (e.g. 192.168.1.x) of the mail server.
   > :warning: **WARNING**: Don't use localhost (127.0.0.1), as this changes the server feedback!

   ```shell
   # Open mysql
   mysql
   ```

   ```mysql
   -- Restore the catch-all entry:
   use mailserver;
   INSERT INTO `mailserver`.`aliases` (`domain`, `source`, `destination`) VALUES ('example.org', '@example.org', 'jack.doe@example.org');
   exit;
   ```

<!-- REFERENCES -->
[1]:Mail-server_Example-data-import
[2]:https://linux.die.net/man/1/swaks