This guide aims to create a _personal_ mail server to simply host a couple of friends and/or family members (a _small_ company at most). With only a limited amount of users to be served the server requirements are not very demanding:

## Knowledge / skill
- Basic understanding of [GNU/Linux][10],
- Basic CLI skills (e.g. [Bash][5]),
- Basic Text editor skills (e.g. [Vim][4]).

## Hardware
- Any modern CPU,
- 1   GB RAM,
- 30  GB storage space (depending on the amount that is expected to be stored),
- 10/100/1000 Mbit/s Ethernet port.

E.g. a [Turris Omnia][1] or a [Rasperry Pi 2][2] system. 

## Software
- Operating system (e.g. [Turris OS][3] or [FreeBSD][4]),
- Text editor (e.g. [Vim][5] or [Nano][9]).

## Network
- Stable broadband internet connection,
- Domain name registration (e.g. `example.org`),
- Static public IP address that is not [blacklisted][6].

> :warning: _**Don't use this setup** if you are looking for a mission-critical enterprise-level mail server! These requirements have not been tested other than in a small-scale personal context!_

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