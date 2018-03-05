<!-- NOTES
- To make this 90% provide tests (testing through `dig` command)? 
-->

The _Sender Policy Framework_ (SPF) is an open standard specifying a technical method to prevent sender address forgery. 

## DNS configuration
Set-up the following DNS record at your domain registrar:

| Domain  | Type  | Content               |
| --------|:-----:| ---------------------:|
| @       | TXT   | v=spf1 mx -all        |

> :information_source: _The SPF record above tells that we use version `1` of `SPF`, that only the resolved `MX` address is allowed to send e-mails and that everything else should be blocked (`-all`)_.
>
> :information_source: All available options are explained [the Openspf site][1].

[1]:http://www.openspf.org/SPF_Record_Syntax