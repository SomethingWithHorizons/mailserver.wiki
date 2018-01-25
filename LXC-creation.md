1. Create the loadbalancer container:
   ```shell
   # Create and start the container
   lxc-create -B btrfs -n loadbalancer -t download -- -d Debian -r Stretch -a $(uname -m)
   lxc-start -n loadbalancer

   # Change the hostname of the container (to do so first dbus has to be installed)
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
> :information_source: To make snapshots:
> ```shell
> lxc-stop -n <container> && lxc-snapshot -n <container> && lxc-start -n <container>
> ```


<!-- REFRENCES -->
[1]:https://www.turris.cz/en/