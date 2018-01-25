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