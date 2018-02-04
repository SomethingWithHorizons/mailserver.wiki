> :wrench: Add port forwards required for PROXY server.

## DNS
Set-up the following DNS records at your domain registrar:

| Domain  | Type  | Content               |
| --------|:-----:| ---------------------:|
| @       | MX    | 10 mail               |
| mail    | A     | `<public IP address>` |
| imap    | CNAME | mail                  |
| smtp    | CNAME | mail                  |
| webmail | CNAME | mail                  |

## Firewall
Make sure the following `TCP` ports are open/forwarded to `mailserver`:
- 25 (SMTP - server to server)
- 587 (SMTP - client to server)
- 993 (IMAP - Server to client)