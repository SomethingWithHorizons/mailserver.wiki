1. Create the proxyserver's container:
   ```shell
   lxc-create -B btrfs -n loadbalancer -t download -- -d Debian -r Stretch -a $(uname -m)
   lxc-start -n proxyserver

   lxc-attach -n proxyserver -- sh -c "apt update && apt upgrade && apt install dbus"
   lxc-attach -n proxyserver -- hostnamectl set-hostname proxyserver
   ```

2. Create the mailserver's container:
    ```shell
    lxc-create -B btrfs -n mailserver -t download -- -d Debian -r Stretch -a  $(uname -m)
    lxc-start -n mailserver

    lxc-attach -n mailserver -- sh -c "apt update && apt upgrade && apt install dbus"
    lxc-attach -n mailserver -- hostnamectl set-hostname mailserver
    ```

3. Create the webmail's container:
    ```shell
    lxc-create -B btrfs -n webmail -t download -- -d Debian -r Stretch -a  $(uname -m)
    lxc-start -n webmail

    lxc-attach -n webmail -- sh -c "apt update && apt upgrade && apt install dbus"
    lxc-attach -n webmail -- hostnamectl set-hostname webmail
    ```
> :warning: _Commands may vary per host distribution ([Turris OS][1] is assumed here)!_
>
> :information_source: _To make snapshots: `lxc-snapshot -n <container>`._

<!-- REFRENCES -->
[1]:https://www.turris.cz/en/