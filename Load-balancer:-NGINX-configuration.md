# Linux: LXC
1. Create the container:

   ```shell
   # HOST
   lxc-create -n loadbalancer -t download -- -d Debian -r Stretch -a armv7l
   ```
   > Command can vary per host distribution ([Turris Omnia][1] assumed here)!
2. Enter the container:

   ```shell
   # HOST
   lxc-attach -n <containername>
   ```

3. Install required packages:

   ```shell
   # CONTAINER
   apt update && apt upgrade -y && apt install -y nginx certbot dbus
   ```

4. Change the container hostname:

   ```shell
   # CONTAINER
   hostnamectl set-hostname loadbalancer
   ```

# FreeBSD: Iocage
1. Create the jail:
   ```shell
   # HOST
   iocage create loadbalancer
   ```
2. Enter the jail:

   ```shell
   # HOST
   iocage console loadbalancer
   ```

3. Install required packages:

   ```shell
   # CONTAINER
   pkg update && pkg upgrade && pkg install nginx py36-certbot
   ```

<!-- REFERENCES -->
[1]:https://omnia.turris.cz/en/