## Prerequisites
- The domain¹ (e.g. `example.org`) pointing towards the [mailserver][1],
- Opened firewall ports: `80` and `443` (or forwarded to the `proxy` container).

> ¹ The guide uses the following example subdomains: `webmail.example.org`, `imap.example.org` and `smtp.example.org`

## Proxy server required packages
The following packages must be installed:
- **nginx** to serve HTTP(S) requests.
- **certbot** to request and maintain certificates to secure connections.

<!-- REFERENCES -->
[1]:Mailserver