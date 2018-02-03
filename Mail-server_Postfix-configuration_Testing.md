<!-- NOTES 
  - Notes here
-->

<!-- GOAL ONE-LINER -->
Verify whether Postfix has been correctly configured for MySQL usage.

<!-- RATIONALE -->
`postmap` can query Postfix via the CLI, using a specific Postfix configuration file. This allows - per configuration file defined in [Postfix-MySQL configuration][1] and assuming the [test data imported earlier][2] - verification whether the configuration files contain the correct information. 

<!-- NUANCE -->
> :information_source: _The catch-all is verified by checking the literal `@example.org` entry in the alias table._

## Procedure
<!-- NARRATIVE FORM -->

<!-- STEP BY STEP -->
```shell
# Verify whether Postfix correctly (in)validates domain names - PASSED reflects correct operation
test 1 -eq `postmap -q example.org mysql:/etc/postfix/mysql-virtual-mailbox-domains.cf` && echo PASSED || echo FAILED
test -z `postmap -q example.com mysql:/etc/postfix/mysql-virtual-mailbox-domains.cf` && echo PASSED || echo FAILED

# Verify whether Postfix correctly (in)validates email addresses - PASSED reflects correct operation
test 1 -eq `postmap -q john.doe@example.org mysql:/etc/postfix/mysql-virtual-mailbox-maps.cf` && echo PASSED || echo 
test -z `postmap -q john.doe@example.com mysql:/etc/postfix/mysql-virtual-mailbox-maps.cf` && echo PASSED || echo FAILED

# Verify whether Postfix correctly resolves aliases - PASSED reflects correct operation
test john.doe@example.org = `postmap -q jane.doe@example.org mysql:/etc/postfix/mysql-virtual-alias-maps.cf` && echo PASSED || echo FAILED
test jack.doe@example.org = `postmap -q @example.org mysql:/etc/postfix/mysql-virtual-alias-maps.cf` && echo PASSED || echo FAILED
test -z `postmap -q foo.bar@example.com mysql:/etc/postfix/mysql-virtual-alias-maps.cf` && echo PASSED || echo FAILED

# Verify whether Postfix correctly resolves mail2mail requests - PASSED reflects correct operation
test john.doe@example.org = `postmap -q john.doe@example.org mysql:/etc/postfix/mysql-email2email.cf` && echo PASSED || echo FAILED
test -z `postmap -q jane.doe@example.org mysql:/etc/postfix/mysql-email2email.cf` && echo PASSED || echo FAILED
```
<!-- REFERENCES -->
[1]:Mail-server_Postfix-MySQL-configuration
[2]:Mail-server_Example-data-import