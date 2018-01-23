1. Create the container:

   ```
   lxc-create -n loadbalancer -t download -- -d Debian -r Stretch -a armv7l
   ```

2. Enter the container:

   ```
   lxc-attach -n <containername>
   ```

3. Install required packages:

   ```
   apt update && apt upgrade -y && apt install -y nginx certbot dbus
   ```

4. Change the container hostname:

   ```
   LXC_NAME:~# hostnamectl set-hostname loadbalancer
   ```