<!-- GOAL ONE-LINER -->
This procedure provides the [functional subsystems][3] with virtual platforms to be installed on.

<!-- RATIONALE -->
The [functional subsystems][3] can be implemented next to each other on a single physical computer. On the other end of  the spectrum, some (often professional) stakeholders prefer to implemented them on various redundant load-balanced scalable virtualized distributed systems. Possibilities are virtually (pun not intended) limitless.
 In this guide the subsystems are deployed in Linux-kernel-sharing [LXC][1] containers in favor of resource efficiency (_personal_ e-mail server).

<!-- NUANCE -->
Functional services deployed in containers are ignorant of the fact that they are hosted in a container. From their "perspective" they simply run on a networked computer. Correspondingly, the rest of this guide's instructions are described deployment-platform agnostic.

> :bulb: This page can simply be skipped should another platform be preferred. As long as it runs [Debian 9 (Stretch)][2], or at least a Debian derivative (as is this is assumed by this guide), the rest of the guide should be perfectly applicable.

## Procedure
<!-- NARRATIVE FORM -->
The containers are build from a GNU/Linux [Debian Stretch][2] template and started after installation. Then the Apt repository is updated to the latest package information, the template packages are upgraded to their latest version and `dbus` gets installed. Lastly the container's hostname is set corresponding to the functional service that it represents (which required the dbus package to be installed).

> :information_source: Technically the hostname-change is optional but advised nevertheless for easy identification.

<!-- STEP BY STEP -->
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
> `brtfs` specifies [BTRFS][4] as the backing store's file-system, enabling incremental `lxc-snapshot -n <container>`.
> > :warning: Requires the underlying file-system of the host to be BTRFS formatted!
>
> `$(uname -m)` returns the CPU architecture of the system, automatically "selecting" the right architecture.



<!-- REFERENCES -->
[1]:https://linuxcontainers.org/
[2]:https://www.debian.org/
[3]:System-overview
[4]:https://en.wikipedia.org/wiki/Btrfs