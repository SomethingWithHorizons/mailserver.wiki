<!-- NOTES 
  - Notes here
-->

<!-- GOAL ONE-LINER -->
Verify whether dovecot has been correctly configured for sending/retrieving/storing mail.

<!-- RATIONALE -->
After configuring dovecot, the mail server should be capable of receiving e-mails. In order to verify the configuration, `swaks` is used to mimic an external SMTP server sending an email _towards the mail server under test_. With mimicking an external SMTP server, a variety of happy flow and error flow scenarios can be explicitly tested.


<!-- NUANCE -->
> :warning: **WARNING**: These tests assumes availability of the [test data imported earlier][1]!

## Procedure
<!-- NARRATIVE FORM -->
<!-- STEP BY STEP -->

1. Execute the following SMTP protocol tests:

   ```shell
   # Send a test e-mail to a known user for an unknown domain - PASSED reflects correct operation
   swaks --to john.doe@unknowndomain.org --from invalid@domain.test --server <MAIL SERVER IP> | grep "454 4.7.1 <john.doe@unknowndomain.org>: Relay access denied" && echo "PASSED" || echo "FAILED"

   # Send a test e-mail that is addressed to a specific alias - PASSED reflects correct operation
   swaks --to jane.doe@example.org --from valid@alias.test --server <MAIL SERVER IP> | grep "5250 2.0.0 Ok: queued as" && echo "PASSED" || echo "FAILED"

   # Send a test e-mail that will be resolved by the catchall - PASSED reflects correct operation
   swaks --to catchall@example.org --from valid@catchall.test --server <MAIL SERVER IP> | grep "5250 2.0.0 Ok: queued as" && echo "PASSED" || echo "FAILED"

   # Send a test e-mail to a known user for a known domain - PASSED reflects correct operation
   swaks --to john.doe@example.org --from valid@useranddomain.test --server <MAIL SERVER IP> | grep "250 2.0.0 Ok: queued as" && echo "PASSED" || echo "FAILED"

   # Send a test e-mail to a valid alias for a known domain - PASSED reflects correct operation
   swaks --to jane.doe@example.org --from valid@alias.test --server <MAIL SERVER IP> | grep "250 2.0.0 Ok: queued as" && echo "PASSED" || echo "FAILED"
   ```

   `<MAIL SERVER IP>` is local IP address (e.g. 192.168.1.x) of the mail server.
   > :warning: **WARNING**: Don't use localhost (127.0.0.1), as this changes the way the mail server will respond!

2. Check the mail.log for correct processing of aliases:

   ```shell
   # Check to see whether the catch-all example is correctly redirected - PASSED reflects correct operation
   cat mail.log | grep "to=<jack.doe@example.org>, orig_to=<catchall@example.org>" && echo "PASSED" || echo "FAILED"

   # Check if the specific alias example is correctly redirected - PASSED reflects correct operation
   cat mail.log | grep "to=<john.doe@example.org>, orig_to=<jane.doe@example.org>" && echo "PASSED" || echo "FAILED"
   ```


3. Remove the catch-all from the MySQL database:

   ```mysql
   DELETE FROM aliases WHERE source='@example.org';
   ```

4. Execute the following SMTP protocol test: 

   ```shell
   # Send a test mail to an unknown user on a valid domain - PASSED reflects correct operation
   swaks --to unknownuser@example.org --from invalid@user.test --server <MAIL SERVER IP> | grep "550 5.1.1 <catchall@example.org>: Recipient address rejected: User unknown in virtual mailbox table" && echo "PASSED" || echo "FAILED"
   ```

   `<MAIL SERVER IP>` is local IP address (e.g. 192.168.1.x) of the mail server.
   > :warning: **WARNING**: Don't use localhost (127.0.0.1), as this changes the way the mail server will respond!

5. Restore the catch-all entry:

   ```mysql
   INSERT INTO `mailserver`.`aliases` (`domain`, `source`, `destination`) VALUES ('example.org', '@example.org', 'jack.doe@example.org');
   ```

<!-- REFERENCES -->
[1]:Mail-server_Example-data-import