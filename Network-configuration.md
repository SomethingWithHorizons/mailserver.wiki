> :wrench: Add port forwards required for PROXY server.

## DNS
Set-up the following DNS records at your domain registrar:

| Domain  |    Type    | Content               |
| --------|:----------:|----------------------:|
| @       | [MX][1]    | 10 mail               |
| mail    | [A][2]     | `<public IP address>` |
| imap    | [CNAME][3] | mail                  |
| smtp    | [CNAME][3] | mail                  |
| webmail | [CNAME][3] | mail                  |

> `@` defines the domain root (e.g. example.org), `10` priority, `mail` refers a specific 'A' record.
>
> `mail` defines a subdomain (e.g. mail.example.org), `<public IP address>` the external ip-address of the mailserver.
>
> `imap`/`smtp`/`webmail` Subdomain aliassing to `mail` (e.g. imap.example.org -> mail.example.org).



## Firewall
Make sure the following `TCP` ports are open/forwarded to `mailserver`:
- 25 (SMTP - server to server)
- 587 (SMTP - client to server)
- 993 (IMAP - Server to client)