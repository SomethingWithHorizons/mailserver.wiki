The _Sender Policy Framework_ (SPF) is an open standard specifying a technical method to prevent sender address forgery. 

## DNS configuration
Set-up the following DNS records at your domain registrar:

| Domain  | Type  | Content               |
| --------|:-----:| ---------------------:|
| @       | TXT   | v=spf1 mx -all        |
