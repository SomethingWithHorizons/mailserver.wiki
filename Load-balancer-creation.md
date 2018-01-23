1. Create the base container:

   ```
   HOST:~# lxc-create -n loadbalancer -t download -- -d Debian -r Stretch -a armv7l
   ```

2. Enter the container:

   ```
   HOST:~# lxc-attach -n <containername>
   ```

3. Install required packages:

   ```
   LXC_NAME:~# apt update -y && apt upgrade -y && apt install -y nginx certbot dbus
   ```

4. Change the container hostname:

   ```
   LXC_NAME:~# lxc-attach -n <containername> -- hostnamectl set-hostname loadbalancer
   ```