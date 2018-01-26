# Creating the Jail containers
One of the methods of setting up the different functional services is by distributing them across Jail containers. In this scenario , a single LX container is created per functional service in the service overview (i.e. proxy server, mail server, webmail server). Note the following settings (adjust where needed): 
* `em0` refers to the network interface to which the container will be linked
* `192.168.1.0/24` refers to the subnet as configured on the network interface that is used
* [iocage][1] is assumed to be preinstalled. To install iocage follow the instructions as described on the website.

## FreeBSD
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

<!-- REFRENCES -->
[1]:https://github.com/iocage/iocage