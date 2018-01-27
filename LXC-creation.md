# Creating LX containers
One of the methods of setting up the different functional services is by distributing them across LX containers. In this scenario, a single LX container is created per functional service in the service overview (i.e. proxyserver, mailserver, webserver). Note the following settings and adjust where desired:
* `btrfs` has been chosen - amongst other reasons - for its support of incremental snapshots
* Debian has been chosen because of personal preference, with Stretch being the latest release.
* `$(uname -m)` returns the CPU architecture of the system on which the command is executed, enabling automatic selection of the applicable architecture

After LX container creation, the hostname is set to match the functional service the LX container represents. This is optional, but advised as it has the benefit of making it easy to identify in what LX container one is working. 

## Turris Omnia

   ```shell
   # Create the proxy server LX container
   lxc-create -B btrfs -n proxyserver -t download -- -d Debian -r Stretch -a $(uname -m)
   lxc-start -n proxyserver
   
   # Update/upgrade OS and set hostname (requires dbus)
   lxc-attach -n webmail -- sh -c "apt update -y && apt upgrade -y  && apt install -y dbus"
   lxc-attach -n proxyserver -- hostnamectl set-hostname proxyserver
   ```
   `$(uname -m)` returns the CPU architecture of the system on which the command is executed, enabling automatic selection of the applicable architecture.

   ```shell
   # Create the mail server's LX container
   lxc-create -B btrfs -n mailserver -t download -- -d Debian -r Stretch -a  $(uname -m)
   lxc-start -n mailserver

   # Update/upgrade OS and set hostname (requires dbus)
   lxc-attach -n webmail -- sh -c "apt update -y && apt upgrade -y  && apt install -y dbus"
   lxc-attach -n mailserver -- hostnamectl set-hostname mailserver
   ```

   ```shell
   # Create the webmail's container
   lxc-create -B btrfs -n webmail -t download -- -d Debian -r Stretch -a  $(uname -m)
   lxc-start -n webmail

   # Update/upgrade OS and set hostname (requires dbus)
   lxc-attach -n webmail -- sh -c "apt update -y && apt upgrade -y  && apt install -y dbus"
   lxc-attach -n webmail -- hostnamectl set-hostname webmail
   ```

> :warning: _Commands may vary per host distribution ([Turris OS][1] is assumed here)!_
>
> :information_source: _To make snapshots: `lxc-snapshot -n <container>`._

<!-- REFRENCES -->
[1]:https://www.turris.cz/en/