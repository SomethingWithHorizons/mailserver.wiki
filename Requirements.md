As this guide aims to create a _personal_ mail server to simply host a couple of friends and/or family members (a _small_ company at most) the server requirements are not very demanding:

## Knowledge / skill
- Basic understanding of [GNU/Linux :link:][10],
- Basic CLI skills (e.g. [Bash :link:][5]),
- Basic Text editor skills (e.g. [Vim :link:][5]).

## Hardware
- Any modern CPU,
- 1   GB RAM,
- 30  GB storage space (i.e. e-mail/attachment storage),
- 10/100/1000 Mbit/s Ethernet port.

E.g. a [RaspberryPi 2 :link:][2] system. 

## Software
- Operating system (e.g. [Turris OS :link:][3]),
- Text editor (e.g. [Vim :link:][5]).

## Network
- Stable broadband internet connection,
- Domain name registration (e.g. `example.org`),
- Static public IP address that is not [blacklisted :link:][6].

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