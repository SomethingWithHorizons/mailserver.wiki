<!-- GOAL ONE-LINER -->
This procedure provides the [functional subsystems][3] with virtual platforms to be installed on.

<!-- RATIONALE -->
The [functional subsystems][3] can be implemented next to each other on a single physical computer. On the other end of  the spectrum, some (often professional) stakeholders prefer to implemented them on various redundant load-balanced scalable virtualized distributed systems. Possibilities are virtually (pun not intended) limitless.
 In this guide the subsystems are deployed in Linux-kernel-sharing [LXC][1] containers in favor of resource efficiency (_personal_ e-mail server).

<!-- NUANCE -->
Functional services deployed in containers are ignorant of the fact that they are hosted in a container. From their "perspective" they simply run on a networked computer. Correspondingly, the rest of this guide's instructions are described deployment-platform agnostic.

> :bulb: This page can be skipped should another platform be preferred. The rest of the guide is applicable as long as it is applied on a [Debian 9 (Stretch)][2], or derivative, equipped system.
## Procedure
<!-- NARRATIVE FORM -->
The containers are build from a GNU/Linux [Debian Stretch][2] template and started after installation. Then the Apt repository is updated to the latest package information, the template packages are upgraded to their latest version and `dbus` gets installed. Lastly the container's hostname is set corresponding to the functional service that it represents (which required 'dbus' to be installed).

> :information_source: Technically the hostname-change is optional but advised for easy identification.

<!-- STEP BY STEP -->

1. Create and configure CERTS:
    ```shell
    # Create the container from template 
    lxc-create -B btrfs -n certs -t download -- -d Debian -r Stretch -a $(uname -m)
    ```
    
    ```shell
    # Start the container
    lxc-start -n certs
    ```

    ```shell
    # Update / install dbus (within the container)
    lxc-attach -n certs -- sh -c "apt update && apt upgrade -y && apt install -y dbus rsyslog"
    ```
    
    ```shell
    # set hostname accordingly (within the container)
    lxc-attach -n certs -- hostnamectl set-hostname certs
    ```
    
    > `brtfs` specifies [BTRFS][4] as backing store, enabling incremental `lxc-snapshot -n <container>`.
    > > :warning: Requires the underlying host file-system to be BTRFS formatted!
    >
    > `$(uname -m)` returns the CPU architecture, to automatically use it as such in this command.



1. Create and configure MAILSERVER:
    ```shell
    # Create the container from template 
    lxc-create -B btrfs -n mailserver -t download -- -d Debian -r Stretch -a $(uname -m)
    ```
    
    ```shell
    # Start the container
    lxc-start -n mailserver
    ```

    ```shell
    # Update / install dbus (within the container)
    lxc-attach -n mailserver -- sh -c "apt update && apt upgrade -y && apt install -y dbus rsyslog"
    ```
    
    ```shell
    # set hostname accordingly (within the container)
    lxc-attach -n mailserver -- hostnamectl set-hostname mailserver
    ```
    
2. Create and configure WEBMAIL:
    ```shell
    # Create the container from template 
    lxc-create -B btrfs -n webmail -t download -- -d Debian -r Stretch -a  $(uname -m)
    ```
    ```shell
    # Start the container
    lxc-start -n webmail
    ```
    
    ```shell
    # Update / install dbus (within the container)
    lxc-attach -n webmail -- sh -c "apt update && apt upgrade -y && apt install -y dbus rsyslog"
    ```
    
    ```shell
    # set hostname accordingly (within the container)
    lxc-attach -n webmail -- hostnamectl set-hostname webmail
    ```
    
3. Create and configure PROXYSERVER:
    ```shell
    # Create the container from template 
    lxc-create -B btrfs -n proxyserver -t download -- -d Debian -r Stretch -a $(uname -m)
    ```
    
    ```shell
    # Start the container
    lxc-start -n proxyserver
    ```
    
    ```shell
    # Update / install dbus (within the container)
    lxc-attach -n proxyserver -- sh -c "apt update && apt upgrade -y && apt install -y dbus rsyslog"
    ```
    
    ```shell
    # set hostname accordingly (within the container)
    lxc-attach -n proxyserver -- hostnamectl set-hostname proxyserver
    ```

3. Create the `/etc/letsencrypt` folder in the proxyserver container, to enable the mailserver to mount that folder (in the next step):

    ```shell
    lxc-attach -n proxyserver -- sh -c "mkdir /etc/letsencrypt"
    ```

4. Append the mailserver and proxyserver container's config with a line to have a mount-point, pointed at the certs directory in the certs container, to have the SSL certificates available within those containers:

    ```shell
    # mailserver
    echo -e "\n\n# Mount configuration" >> $(lxc-config lxc.lxcpath)/mailserver/config
    echo -e "lxc.mount.entry = $(lxc-config lxc.lxcpath)/certs/rootfs/etc/dehydrated/certs etc/certs none bind,ro,create=dir 0 0" >> $(lxc-config lxc.lxcpath)/mailserver/config

    # proxyserver
    echo -e "\n\n# Mount configuration" >> $(lxc-config lxc.lxcpath)/proxyserver/config
    echo -e "lxc.mount.entry = $(lxc-config lxc.lxcpath)/certs/rootfs/etc/dehydrated/certs etc/certs none bind,ro,create=dir 0 0" >> $(lxc-config lxc.lxcpath)/proxyserver/config
    ```
    > `$(lxc-config lxc.lxcpath)` resolves to the LXC-base path.
    >
    > `create=dir` creates the directory (mount point) if it does not exist in the mailserver container yet.

5. Restart the mailserver and proxyserver containers to have the mount-point available:
    ```shell
    # mailserver
    lxc-stop -t 10 -n mailserver
    lxc-start -n mailserver

    # proxyserver
    lxc-stop -t 10 -n proxyserver
    lxc-start -n proxyserver
    ```


<!-- REFERENCES -->
[1]:https://linuxcontainers.org/
[2]:https://www.debian.org/
[3]:System-overview
[4]:https://en.wikipedia.org/wiki/Btrfs
