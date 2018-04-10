## DNS

Set-up the following DNS records at your domain registrar to define the required DNS reference alias mappings, from (sub)domains to specific ip-address or relative to each other:

| Host    |    Type    | Content               |
|:--------|:----------:|----------------------:|
| @       | [MX][1]    | 10 @                  |
| @       | [A][1]     | `<public IP address>` |
| imap    | [CNAME][1] | @                     |
| smtp    | [CNAME][1] | @                     |
| webmail | [CNAME][1] | @                     |

> `@` domain root (e.g. example.org) being the alias `MX` source, relatively referring - with priority `10` - to `@` (i.e. the specific 'A' record) as its target. E.g. mails go to -> `@` ('A' record; in-turn referring to an IP).
>
> `@` domain root (e.g. example.org) being the alias `A` source, absolutely referring to `<public IP address>` (the external ip-address of the mailserver as the target) as its target. E.g. example.org -> 123.234.123.12
>
> `imap`/`smtp`/`webmail` subdomains (i.e. webmail.example.org, etc.) being alias sources, relatively referring to `@` (i.e. the specific 'A' record) as its target. E.g. imap.example.org -> ('A' record; in-turn referring to an IP).

## Firewall
Make sure the following `TCP` ports are open/forwarded to your servers:

### To: Mailserver
- TCP/25 (SMTP - server to server) <!-- EXPLAIN WHY -->
- TCP/587 (SMTP - client to server) <!-- EXPLAIN WHY -->
- TCP/993 (IMAP - client to server) <!-- EXPLAIN WHY -->
- TCP/4190 (MANAGESIEVE - client to server) <!-- EXPLAIN WHY -->

### To: Proxyserver
- TCP/80 (HTTP - client to server) <!-- EXPLAIN WHY (to be able to request Let's Encrypt certificates)? -->
- TCP/443 (HTTPS - client to server) <!-- EXPLAIN WHY (to enable https connections to the webmail)? -->

<!-- REFERENCES -->
[1]:https://pressable.com/blog/2014/12/23/dns-record-types-explained/