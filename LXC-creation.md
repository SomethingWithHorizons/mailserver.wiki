# Creating LXC containers
After LXC container creation, its hostname is set to represent the functional service that the container hosts. This is optional, but advised as it has the benefit of making it easy to identify in what LX container one is working: 

1. Create, start, update the **mailserver** container and name it appropriately (requiring `dbus`):
   ```shell
   # Create and start
   lxc-create -B btrfs -n mailserver -t download -- -d Debian -r Stretch -a $(uname -m)
   lxc-start -n mailserver

   # Update / install dbus and set hostname
   lxc-attach -n mailserver -- sh -c "apt update && apt upgrade -y && apt install -y dbus"
   lxc-attach -n mailserver -- hostnamectl set-hostname mailserver
   ```

2. Create, start, update the **webmail** container and name it appropriately (requiring `dbus`):
   ```shell
   # Create and start
   lxc-create -B btrfs -n webmail -t download -- -d Debian -r Stretch -a  $(uname -m)
   lxc-start -n webmail

   # Update / install dbus and set hostname
   lxc-attach -n webmail -- sh -c "apt update && apt upgrade -y && apt install -y dbus"
   lxc-attach -n webmail -- hostnamectl set-hostname webmail
   ```

3. Create, start, update the **proxy server** container and name it appropriately (requiring `dbus`):
   ```shell
   # Create and start
   lxc-create -B btrfs -n proxyserver -t download -- -d Debian -r Stretch -a $(uname -m)
   lxc-start -n proxyserver

   # Update / install dbus and set hostname
   lxc-attach -n proxyserver -- sh -c "apt update && apt upgrade -y && apt install -y dbus"
   lxc-attach -n proxyserver -- hostnamectl set-hostname proxyserver
   ```

> `$(uname -m)` returns the CPU architecture of the system on which the it issued, enabling automatic architecture selection.
>
> `-B btrfs` specifies [BTRFS][2] as the container's backing store's file system, enabling incremental container snapshots.
>
> :warning: _An underlying BTRFS file system is required for BTRFS backing store functionality!_
>
> :warning: _Commands may vary per host distribution ([Turris OS][1] is assumed here)!_
>
> :information_source: _To make snapshots: `lxc-snapshot -n <container>`._

<!-- REFRENCES -->
[1]:https://www.turris.cz/en/
[2]:https://en.wikipedia.org/wiki/Btrfs