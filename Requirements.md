The envisioned server requirements are not very demanding as this guide aims to create a _personal_ mail server to host a couple of friends and/or family members (a _small_ company at most):

## Knowledge / skill
- Basic understanding of [GNU/Linux][10],
- Basic CLI skills (e.g. [Bash][5]),
- Basic Text editor skills (e.g. [Vim][12]).

## Hardware
- Any modern CPU,
- 1   GB RAM,
- 30  GB storage space (i.e. e-mail/attachment storage),
- 10/100/1000 Mbit/s Ethernet port.

> :information_source: E.g. a [RaspberryPi 2][2] system. 

## Software
- Operating system (e.g. [Turris OS][3]),
- Text editor (e.g. [Vim][12]).

## Network
- Stable broadband internet connection,
- Domain name registration (e.g. `example.org`), See [Network preparation][11] for configuration instructions.
- Static public IP address that is not [blacklisted][6].

> :warning: **CAUTION** Do not use this setup as a enterprise-level mission-critical e-mail server (it my technically work, but it is not tested as such)!


<!-- REFERENCES -->
[1]:https://omnia.turris.cz/en/
[2]:https://www.raspberrypi.org/
[3]:https://github.com/CZ-NIC/turris-os/releases
[4]:https://www.freebsd.org/
[5]:https://www.gnu.org/software/bash/
[6]:https://mxtoolbox.com/blacklists.aspx
[7]:https://www.chiark.greenend.org.uk/~sgtatham/putty/
[8]:https://openvpn.net/
[9]:https://www.nano-editor.org/
[10]:https://en.wikipedia.org/wiki/Linux
[11]:Network-preparation
[12]:https://www.vim.org/