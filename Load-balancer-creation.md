1. Create the container:

   ```
   # HOST
   lxc-create -n loadbalancer -t download -- -d Debian -r Stretch -a armv7l
   ```

2. Enter the container:

   ```
   # HOST
   lxc-attach -n <containername>
   ```

3. Install required packages:

   ```
   # CONTAINER
   apt update && apt upgrade -y && apt install -y nginx certbot dbus
   ```

4. Change the container hostname:

   ```
   # CONTAINER
   hostnamectl set-hostname loadbalancer
   ```