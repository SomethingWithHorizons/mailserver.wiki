The _Sender Policy Framework_ (SPF) is an open standard specifying a technical method to prevent sender address forgery. 

## DNS configuration
Set-up the following DNS record at your domain registrar, The syntax is explained over [here][1]:

| Domain  | Type  | Content               |
| --------|:-----:| ---------------------:|
| @       | TXT   | v=spf1 mx -all        |

[1]:http://www.openspf.org/SPF_Record_Syntax