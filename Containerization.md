<!-- GOAL: Bold one-liner describing the aim of the procedure -->
**Provide the [functional subsystems][10] with a platform to be installed on.**

<!-- RATIONALE: 1) context, 2) reason, 3) nuances (in that order!) -->
 The subsystems can be implemented next to each other on a single physical computer. On the other end of the spectrum, some (often professional) stakeholders prefer to implemented them on various redundant load-balanced scalable virtualized distributed systems. Possibilities are virtually (pun not intended) limitless.
 In this guide the subsystems are deployed in kernel sharing containers in favor of resource efficiency (Remember? Personal e-mail server).
 However this is not mandatory. Should other options be available, than this part of the guide can simply be skipped, as long as they run GNU/Linux (Debian Stretch) which is assumed by this guide to be the functional OS for the subsystems.

> :information_source: _Functional services deployed in containers are ignorant of the fact that they are hosted in a container. From their "perspective" they simply run on a networked GNU/Linux (Debian Stretch) machine. Correspondingly, with the exception of the containerization itself, instructions in this guide are described deployment-platform agnostic. In other words; this guide should be usable for any installation platform from [chapter three onward][8], whether LXC-containers, FreeBSD-jails, or simple "metal" computers are used for deployment, as long as they run GNU/Linux (Debian Stretch)._

<!-- STORY: The procedure in narrative form  -->
Both procedures for [LXC][1] and [Iocage jails][2] are described below. EIther should be used, depending on personal preference or on system availability (the first is Linux based while the latter is tied to FreeBSD). In both cases the containers themselves (as opposed to their hosts) are build from a GNU/Linux [Debian Stretch][9] template. Also each container's hostname is set corresponding to the functional service that it represents. The latter is optional but advised for easy identification.

## LXC Containerization
```shell
# Create and start the MAILSERVER container
lxc-create -B btrfs -n mailserver -t download -- -d Debian -r Stretch -a $(uname -m)
lxc-start -n mailserver

# Update / install dbus and set hostname accordingly
lxc-attach -n mailserver -- sh -c "apt update && apt upgrade -y && apt install -y dbus"
lxc-attach -n mailserver -- hostnamectl set-hostname mailserver
```
```shell
# Create and start the WEBMAIL container
lxc-create -B btrfs -n webmail -t download -- -d Debian -r Stretch -a  $(uname -m)
lxc-start -n webmail

# Update / install dbus and set hostname accordingly
lxc-attach -n webmail -- sh -c "apt update && apt upgrade -y && apt install -y dbus"
lxc-attach -n webmail -- hostnamectl set-hostname webmail
```
```shell
# Create and start the PROXY SERVER container
lxc-create -B btrfs -n proxyserver -t download -- -d Debian -r Stretch -a $(uname -m)
lxc-start -n proxyserver

# Update / install dbus and set hostname accordingly
lxc-attach -n proxyserver -- sh -c "apt update && apt upgrade -y && apt install -y dbus"
lxc-attach -n proxyserver -- hostnamectl set-hostname proxyserver
```
   > `brtfs` makes 'lxc-snapshot' and 'lxc-clone' use [BTRFS][12]' layered file system options to enable incremental container snapshots.
   > > :warning: _An underlying BTRFS file system is required for BTRFS backing store functionality!_
   > >
   > > :information_source: _To make snapshots issue: `lxc-snapshot -n <container>`._
   >
   > `$(uname -m)` returns the CPU architecture of the system to enable automatic architecture selection for this command.



## Iocage containerization

```shell
# Create and start the proxy server's container
iocage create -n proxyserver -r 11.1-RELEASE ip4_addr="em0|192.168.1.10/24"
iocage start proxyserver
```

```shell
# Create and start the mail server's container
iocage create -n mailserver -r 11.1-RELEASE ip4_addr="em0|192.168.1.11/24"
iocage start mailserver
```

```shell
# Create and start the webmail server's container
iocage create -n webmail -r 11.1-RELEASE ip4_addr="em0|192.168.1.12/24"
iocage start webmail
```
> `em0` refers to the network interface to which the container will be linked
>
> `192.168.1.0/24` refers to the subnet as configured on the network interface that is used


<!-- REFERNCES -->
[1]:https://linuxcontainers.org/
[2]:https://github.com/iocage/iocage
[3]:https://omnia.turris.cz/en/
[4]:http://www.freenas.org/
[5]:https://github.com/SomethingWithHorizons/mailserver/wiki/Mailserver
[6]:https://github.com/SomethingWithHorizons/mailserver/wiki/Webmail
[7]:https://github.com/SomethingWithHorizons/mailserver/wiki/Proxy-server
[8]:Mail-server
[9]:https://www.debian.org/
[10]:System-overview
[12]:https://en.wikipedia.org/wiki/Btrfs