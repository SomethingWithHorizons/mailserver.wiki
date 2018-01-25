1. Create the loadbalancer container:
   ```shell
   #Creat the container (with btrfs as its backing store) from a downloaded template (Debian Stretch for the architecture at hand.
   lxc-create -B btrfs -n loadbalancer -t download -- -d Debian -r Stretch -a $(uname -m)
   lxc-start -n loadbalancer
   lxc-attach -n loadbalancer -- sh -c "apt update && apt upgrade && apt install dbus"
   lxc-attach -n loadbalancer -- hostnamectl set-hostname loadbalancer
   lxc-stop -n loadbalancer && lxc-snapshot -n loadbalancer && lxc-start -n loadbalancer
   ```

2. Create the mailserver container:
    ```shell
    lxc-create -B btrfs -n mailserver -t download -- -d Debian -r Stretch -a  $(uname -m)
    lxc-start -n mailserver 
    lxc-attach -n mailserver -- sh -c "apt update && apt upgrade && apt install dbus"
    lxc-attach -n mailserver -- hostnamectl set-hostname mailserver
    lxc-stop -n mailserver && lxc-snapshot -n mailserver && lxc-start -n mailserver
    ```

3. Create the webmail container:
    ```shell
    lxc-create -B btrfs -n webmail -t download -- -d Debian -r Stretch -a  $(uname -m)
    lxc-start -n webmail
    lxc-attach -n webmail -- sh -c "apt update && apt upgrade && apt install dbus"
    lxc-attach -n webmail -- hostnamectl set-hostname webmail
    lxc-stop -n webmail && lxc-snapshot -n webmail && lxc-start -n webmail
    ```
> :warning: Commands may vary per host distribution ([Turris OS][1] is assumed here)!

<!-- REFRENCES -->
[1]:https://www.turris.cz/en/