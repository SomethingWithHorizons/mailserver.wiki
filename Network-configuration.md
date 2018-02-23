> :wrench: Add port forwards required for PROXY server.

## DNS
Set-up the following DNS records at your domain registrar to define the required DNS references:

| Host    |    Type    | Content               |
|:--------|:----------:|----------------------:|
| @       | [MX][1]    | 10 mail               |
| mail    | [A][1]     | `<public IP address>` |
| imap    | [CNAME][1] | mail                  |
| smtp    | [CNAME][1] | mail                  |
| webmail | [CNAME][1] | mail                  |

> `@` domain root (e.g. example.org) as source, `10` priority, `mail` the specific 'A' record target
>
> `mail` defines a subdomain reference (e.g. mail.example.org), `<public IP address>` the external ip-address of the mailserver.
>
> `imap`/`smtp`/`webmail` Subdomain aliassing to `mail` (e.g. imap.example.org -> mail.example.org).



## Firewall
Make sure the following `TCP` ports are open/forwarded to `mailserver`:
- 25 (SMTP - server to server)
- 587 (SMTP - client to server)
- 993 (IMAP - Server to client)


<!-- REFERENCES -->
[1]:https://pressable.com/blog/2014/12/23/dns-record-types-explained/