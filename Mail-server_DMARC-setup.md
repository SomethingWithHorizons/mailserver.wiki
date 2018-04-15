Set-up the following DNS record at your domain registrar to enable the strictest DMARC implementation possible:

| Domain  | Type  | Content               |
| --------|:-----:| ---------------------|
| _dmarc | TXT   | v=DMARC1; p=reject; sp=reject; adkim=s; aspf=s; pct=100; fo=1; rua=mailto:user@example.org; ruf=mailto:user@example.org;|

> :warning: Replace `user@example.org` with the account that should receive the DMARK messages (2x).
>
> `v=DMARC1` defines te DMARC version applicable.
>
> `p=reject` if the DKIM check fails, reject the e-mail (for top-level domain).
>
> `sp=reject` if the DKIM check fails, reject the e-mail (for sub-level domain).
>
> `adkim=s` DKIM domain name must match sender's domain name.
>
> `aspf=s` DKIM domain name must match MAIL FROM entry sent by MTA.
>
> `pct=100` all mails sent by this domain must pass the DMARC checks.
>
> `fo=1` inform the admin if any check fails.
>
> `rua=mailto:user@example.org` to what address to send the aggregated reports.
>
> `ruf=mailto:user@example.org` to what address to send the failure reports.
