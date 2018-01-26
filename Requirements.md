# Purpose of the mail server
The mail server as envisioned in this tutorial is built for the purpose of removing the dependency on centralized mail hosts like hotmail, gmail etc. and regaining control on your own data. Our own use case is typical single household usage (i.e. serving mail for 1-10 persons with inbox limits equal to those of typical "free" mail hosts like gmail). 

> :warning: _If you are looking for an enterprise level mail server, **don't use this setup**_.

## Hardware
With the low number of users that will be served by the mail server, the demands on the hardware are limited: 

- 900 MHz CPU,
- 1   GB RAM,
- 30  GB storage space.
- 100 Mbit/s Ethernet port

Some practical examples of hardware that should be capable of running the mail server according to the described purpose are [Turris Omnia][1] or [Rasperry Pi 2+][2]. 

## Network
Just as with the hardware, our demands on networking to achieve an acceptable performance are limited, but in this case, some specific preconditions need to be met in order to _functionally_ support the mail server: 

- Internet connection: 50Mbit/s download, 10Mbit/s upload,
- Domain name registration (e.g. `example.org`),
- Static IP address that is not [blacklisted][6] from sending emails.

## Software
The software required to run on the server is limited to the Operating System and any tools that assist in the development of the mail server. 

**For the OS** a GNU/Linux Operating System is assumed. As with most server environments, it is strongly advised to stay away from any specific distros that run a graphical desktop interface, as this takes up resources that otherwise could be spent on running the services needed for the mail server. Some suggestions on OS are: 

- [Turris OS][3]
- [FreeBSD][4]

**On supporting tools** the minimum required is a text editor, but tools like an SSH client and/or VPN support might provide to be invaluable to make life easier. Some suggestions on tools: 

- Text editor (e.g. [Vim][5]).
- SSH client (e.g. [Putty][7]).
- VPN Server (e.g. [OpenVPN][8]).

## Knowledge / skill
- Basic Command Line Interface skills (e.g. [Bash][5]),
- Basic Text editor skills (e.g. [Vim][4]).

<!-- REFERENCES -->
[1]:https://omnia.turris.cz/en/
[2]:https://www.raspberrypi.org/
[3]:https://github.com/CZ-NIC/turris-os/releases
[4]:https://www.freebsd.org/
[5]:https://www.gnu.org/software/bash/
[6]:http://www.anti-abuse.org/multi-rbl-check/
[7]:https://www.chiark.greenend.org.uk/~sgtatham/putty/
[8]:https://openvpn.net/