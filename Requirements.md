The mail server as envisioned in this tutorial is built for the purpose of running your personal mail server (to host a couple of friends and/or family members or maybe even a small company). With only a limited amount of users to be served by the mail server, the related requirements are fairly forgiving correspondingly.

## Hardware
- 900 MHz CPU (but any CPU will do really),
- 1   GB RAM,
- 30  GB storage space (depending on the amount that is expected to be stored),
- 10/100/1000 Mbit/s Ethernet port.

Some practical examples of hardware that should be capable of running the mail server according to the described purpose are [Turris Omnia][1] or [Rasperry Pi 2+][2]. 

## Network
- Stable broadband internet connection,
- Domain name registration (e.g. `example.org`),
- Static public IP address (not [blacklisted][6]).

## Software
- Operating system of choice (tested on: [Turris OS][3] and [FreeBSD][4]),
- Text editor (e.g. [Vim][5]).

## Knowledge / skill
- Basic understanding of GNU/Linux,
- Basic [Bash][5] (shell) skills,
- Basic Text editor skills (e.g. [Vim][4]).

> :warning: _These requirements may or may not fit large scale operation. It has not been tested other than in a personal non-critical context. **Don't use this setup** if you are looking for an enterprise-level mail server without having thoroughly tested your setup first. The authors of this guide do not accept any liability for any consequences of deploying what is written in this guide. **USE AT YOUR OWN RISK!**_

<!-- REFERENCES -->
[1]:https://omnia.turris.cz/en/
[2]:https://www.raspberrypi.org/
[3]:https://github.com/CZ-NIC/turris-os/releases
[4]:https://www.freebsd.org/
[5]:https://www.gnu.org/software/bash/
[6]:https://mxtoolbox.com/blacklists.aspx
[7]:https://www.chiark.greenend.org.uk/~sgtatham/putty/
[8]:https://openvpn.net/