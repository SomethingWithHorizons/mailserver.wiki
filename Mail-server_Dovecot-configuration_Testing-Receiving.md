<!-- NOTES 
  - Notes here
-->

<!-- GOAL ONE-LINER -->
Verify whether dovecot has been correctly configured for sending/retrieving/storing mail.

<!-- RATIONALE -->
After configuring dovecot, the mail server should be capable of sending and receiving e-mails. In order to verify the configuration, a separate system capable of sending e-mails is required. The prerequisites to this system are: 

* Connected to the mail server via a local network connection
* Runs on Linux
* is allowed to edit its `/etc/hosts` file

Since this guide uses containerization, the procedure below includes an optional step to create a test server container.

<!-- NUANCE -->
> :warning: **WARNING**: These tests assumes availability of the [test data imported earlier][1]!

## Procedure
<!-- NARRATIVE FORM -->
<!-- STEP BY STEP -->
0. (Optional) Prepare the needed test environment:

   ```shell
   # Create and start the TESTSERVER container
   lxc-create -B btrfs -n testserver -t download -- -d Debian -r Stretch -a  $(uname -m)
   lxc-start -n testserver 

   # Update / install dbus and set hostname accordingly
   lxc-attach -n testserver -- sh -c "apt update && apt upgrade -y && apt install -y dbus"
   lxc-attach -n testserver -- hostnamectl set-hostname testserver
   ```

1. **On the test server**, prepare the system to enable execution of the test cases: 

   ```shell
   # Install swaks (required for testing)
   apt install -y swaks

   # Configure /etc/hosts file to resolve our test domain names to our mail server
   echo "<MAIL SERVER IP>     example.org" >> /etc/hosts
   echo "<MAIL SERVER IP>     unknowndomain.org" >> /etc/hosts
   ```

   `<MAIL SERVER IP>` needs to be replaced with the local IP address of the **mail server** that we are about to test!

2. **On the test server**, execute the following SMTP protocol tests:

   ```shell
   # Send a test e-mail to a known user for an unknown domain - PASSED reflects correct operation
   swaks --to john.doe@unknowndomain.org --from invalid@domain.test | grep "454 4.7.1 <john.doe@unknowndomain.org>: Relay access denied" && echo "PASSED" || echo "FAILED"

   # Send a test e-mail that is addressed to a specific alias - PASSED reflects correct operation
   swaks --to jane.doe@example.org --from valid@alias.test | grep "5250 2.0.0 Ok: queued as" && echo "PASSED" || echo "FAILED"

   # Send a test e-mail that will be resolved by the catchall - PASSED reflects correct operation
   swaks --to catchall@example.org --from valid@catchall.test | grep "5250 2.0.0 Ok: queued as" && echo "PASSED" || echo "FAILED"

   # Send a test e-mail to a known user for a known domain - PASSED reflects correct operation
   swaks --to john.doe@example.org --from valid@useranddomain.test | grep "250 2.0.0 Ok: queued as" && echo "PASSED" || echo "FAILED"

   # Send a test e-mail to a valid alias for a known domain - PASSED reflects correct operation
   swaks --to jane.doe@example.org --from valid@alias.test | grep "250 2.0.0 Ok: queued as" && echo "PASSED" || echo "FAILED"
   ```
3. **On the mail server**, remove the catch-all from the MySQL database:

   ```mysql
   DELETE FROM aliases WHERE source='@example.org';
   ```

4. **On the test server**, execute the following SMTP protocol test: 

   ```shell
   # Send a test mail to an unknown user on a valid domain - PASSED reflects correct operation
   swaks --to unknownuser@example.org --from invalid@user.test | grep "550 5.1.1 <catchall@example.org>: Recipient address rejected: User unknown in virtual mailbox table" && echo "PASSED" || echo "FAILED"
   ```

5. **On the mail server**, check the mail.log for correct processing of aliases:

   ```shell
   # Check to see whether the catch-all example is correctly redirected - PASSED reflects correct operation
   cat mail.log | grep "to=<jack.doe@example.org>, orig_to=<catchall@example.org>" && echo "PASSED" || echo "FAILED"

   # Check if the specific alias example is correctly redirected - PASSED reflects correct operation
   cat mail.log | grep "to=<john.doe@example.org>, orig_to=<jane.doe@example.org>" && echo "PASSED" || echo "FAILED"
   ```

6. **On the mail server**, restore the catch-all entry:
   ```mysql
   INSERT INTO `mailserver`.`aliases` (`domain`, `source`, `destination`) VALUES ('example.org', '@example.org', 'jack.doe@example.org');
   ```
   > :information_source: _This step is not mandatory, but can prevent confusion when repeating any of the tests in this guide at a later stage._

7. **On the test server**, remove the entries added earlier in `/etc/hosts`:

   ```diff
   ...
   - <MAIL SERVER IP>     example.org
   - <MAIL SERVER IP>     unknowndomain.org
   ``` 

   > :information_source: _This step is not mandatory, but can prevent confusion when repeating any of the tests in this guide at a later stage._

<!-- REFERENCES -->
[1]:Mail-server_Example-data-import