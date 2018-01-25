* Plaatje systeemoverview
* uitleg over de hoofdsystemen (proxyserver, mailserver, webserver) 


## LXC

1. Create the loadbalancer container:
   ```shell
   lxc-create -B btrfs -n loadbalancer -t download -- -d Debian -r Stretch -a $(uname -m)
   lxc-start -n loadbalancer

   lxc-attach -n loadbalancer -- sh -c "apt update && apt upgrade && apt install dbus"
   lxc-attach -n loadbalancer -- hostnamectl set-hostname loadbalancer
   ```

2. Create the mailserver container:
    ```shell
    lxc-create -B btrfs -n mailserver -t download -- -d Debian -r Stretch -a  $(uname -m)
    lxc-start -n mailserver

    lxc-attach -n mailserver -- sh -c "apt update && apt upgrade && apt install dbus"
    lxc-attach -n mailserver -- hostnamectl set-hostname mailserver
    ```

3. Create the webmail container:
    ```shell
    lxc-create -B btrfs -n webmail -t download -- -d Debian -r Stretch -a  $(uname -m)
    lxc-start -n webmail

    lxc-attach -n webmail -- sh -c "apt update && apt upgrade && apt install dbus"
    lxc-attach -n webmail -- hostnamectl set-hostname webmail
    ```
> :warning: Commands may vary per host distribution ([Turris OS][1] is assumed here)!
>
> :information_source: To make snapshots: `lxc-snapshot -n <container>`.

## BSD Jails

In this part of the guide we'll assume that you already have [iocage][1] installed/configured and that your network is on interface `em0` with subnet `192.168.1.0/24`.

1. Create and start the loadbalancer container:
   ```shell
   iocage create -n loadbalancer -r 11.1-RELEASE ip4_addr="em0|192.168.1.10/24"
   iocage start loadbalancer
   ```

2. Create and start the mailserver container:
    ```shell
    iocage create -n mailserver -r 11.1-RELEASE ip4_addr="em0|192.168.1.11/24"
    iocage start mailserver
    ```

3. Create and start the webmail container:
    ```shell
    iocage create -n webmail -r 11.1-RELEASE ip4_addr="em0|192.168.1.12/24"
    iocage start webmail
    ```

> _NB: This guide is [FreeNAS][2] compatible._

<!-- REFRENCES -->
[1]:https://github.com/iocage/iocage
[2]:http://www.freenas.org/


<!-- REFRENCES -->
[1]:https://www.turris.cz/en/


<!-- REFERNCES -->
[1]:https://github.com/SomethingWithHorizons/mailserver/wiki/LXC-creation
[2]:https://github.com/SomethingWithHorizons/mailserver/wiki/FreeBSD-jail-creation