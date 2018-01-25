## Prerequisites
- DNS registration i.e. domain name (e.g. `example.org`).
- Tee domain¹ (`example.org`) points towards the mailserver.
- Port `80` and `443` is open (or forwarded to the `loadbalancer` container)


> ¹ We'll cover the following subdomains: `webmail.example.org`, `imap.example.org` and `smtp.example.org`