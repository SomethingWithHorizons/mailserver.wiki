**Provide the [functional subsystems][10] with a platform to be installed on.** They can be implemented next to each other on a single physical computer. In some (often professional) contexts they are implemented on various different (virtualized) computers.

In this guide they are deployed in kernel sharing containers in order to save resources, running a GNU/Linux ([Debian Stretch][9]) instance as their operating system. Also each container's hostname is set corresponding to the functional service that it represents. The latter is optional but advised for easy identification.

Writing this guide both a [Turris Omnia][3] and a [FreeNAS][4] device were used for "metal hosts". They respectively offered [LXC][1] and [Iocage jails][2] as their native containerization platforms which will therefore both be described. It is up to you to choose what system you want to use.

> :information_source: _Functional services deployed in containers are ignorant of the fact that they are hosted in a container. From their "perspective" they simply run on a networked GNU/Linux (Debian Stretch) machine. Correspondingly, with the exception of the containerization itself, instructions in this guide are described deployment-platform agnostic. In other words; this guide should be usable for any installation platform from [chapter three onward][8], whether LXC-containers, FreeBSD-jails, or simple "metal" computers are used for deployment, as long as they run GNU/Linux (Debian Stretch)._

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
   > `$(uname -m)` returns the CPU architecture of the system on which the it issued, enabling automatic architecture selection.
   >
   > `-B btrfs` specifies [BTRFS][12] as the container's backing store's file system, enabling incremental container snapshots.

> :warning: _An underlying BTRFS file system is required for BTRFS backing store functionality!_
>
> :information_source: _To make snapshots issue: `lxc-snapshot -n <container>`._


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