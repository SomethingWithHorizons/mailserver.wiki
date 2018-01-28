> :wrench: Add port forwards required for PROXY server.
>
> :wrench: Add port forwards required for Web-mail.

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
- 25 (SMTP - Incoming)
- 587 (SMTP - Outgoing)
- 993 (IMAP - Client)