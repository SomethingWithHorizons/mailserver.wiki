<!-- NOTES 
  - Notes here
-->

<!-- GOAL ONE-LINER -->
Verify whether dovecot has been correctly configured for sending/retrieving/storing mail.

<!-- RATIONALE -->
Using `mail`, the entire chain of SMTP server (Postfix), IMAP server (Dovecot) and database (MySQL) can be used to verify sending and retrieve e-mails, including verification of invalid domains/users and aliases.

<!-- NUANCE -->
> :warning: **WARNING**: These tests assumes availability of the [test data imported earlier][1]!

## Procedure
<!-- NARRATIVE FORM -->
<!-- STEP BY STEP -->
2. Verify that invalid domains are rejected

   ```shell
   # Send an e-mail using a domain that is unknown in our system
   date | mail john.doe@foobar.com

   # Check that there is no foobar.com folder in vmail - PASSED reflects correct operation.
   test -d /var/vmail/foobar.com && echo FAILED || echo PASSED
   
   # Check the mail.log file to see what happened to the e-mail sent
   # Below command should return a line stating "
   cat /var/log/mail.log | grep john.doe@foobar.com

   ```

<!-- REFERENCES -->
[1]:Mail-server_Example-data-import


```shell
apt install -y mutt
```

```shell
mutt -f imap://john.doe@example.org@127.0.0.1
```
![succesful](https://user-images.githubusercontent.com/363388/35484366-3fe0dd06-044f-11e8-9979-1ef00e137d98.png)