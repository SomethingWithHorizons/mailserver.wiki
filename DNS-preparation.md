Set-up the following DNS records at your domain registrar:

| Domain | Type  | Content               |
| -------|:-----:| ---------------------:|
| @      | MX    | 10 mail               |
| mail   | A     | `<public IP address>` |
| imap   | CNAME | mail                  |
| smtp   | CNAME | mail                  |
