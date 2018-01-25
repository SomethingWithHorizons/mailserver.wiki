## Prerequisites
- DNS registration i.e. domain name (e.g. `example.org`).
- Domain(1) is pointing towards the (to be) mailserver
- Port `80` and `443` is open (or forwarded to the `loadbalancer` container)


> 1) We'll cover the following subdomains: `webmail.example.org`, `imap.example.org` and `smtp.example.org`