> :warning: _[Example data](Mail-server_Example-data-import) required!_

```shell
# TEST should be tested positive (expected output: 1)
test 1 -eq `postmap -q example.org mysql:/etc/postfix/mysql-virtual-mailbox-domains.cf` && echo PASSED || echo FAILED

# TEST should be tested negative (no output expected)
test -z `postmap -q example.com mysql:/etc/postfix/mysql-virtual-mailbox-domains.cf` && echo PASSED || echo FAILED
```

## User existence check
```shell
# TEST should be tested positive (expected output: 1)
postmap -q john.doe@example.org mysql:/etc/postfix/mysql-virtual-mailbox-maps.cf

# TEST should be tested negative (no output expected)
postmap -q john.doe@example.com mysql:/etc/postfix/mysql-virtual-mailbox-maps.cf
```

## Alias check
```shell
# TEST should be tested positive (expected output: john.doe@example.org)
postmap -q jane.doe@example.org mysql:/etc/postfix/mysql-virtual-alias-maps.cf

# TEST should be tested negative (no output expected)
postmap -q foo.bar@example.com mysql:/etc/postfix/mysql-virtual-alias-maps.cf
```

## Catchall
```shell
# TEST should be tested positive (expected output: john.doe@example.org)
postmap -q john.doe@example.org mysql:/etc/postfix/mysql-email2email.cf

# TEST should be tested negative (no output expected)
postmap -q jane.doe@example.org mysql:/etc/postfix/mysql-email2email.cf
```