1. Create the base container:
   ```
   HOST:~# lxc-create -n loadbalancer -t download -- -d Debian -r Stretch -a armv7l
   ```
2. Enter the container and change its hostname
   ```
   CONTAINER:~# lxc-attach -n <containername>
   ```
   > This guide uses Debian Strech 9.x for its base.

2. Install the required packages:

   ```
   apt install nginx certbot
   ```