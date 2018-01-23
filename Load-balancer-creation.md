1. Create the base container:

   ```
   HOST:~# lxc-create -n loadbalancer -t download -- -d Debian -r Stretch -a armv7l
   ```

2. Enter the container:

   ```
   CONTAINER:~# lxc-attach -n <containername>
   ```

3. Enter the container:

   ```
   CONTAINER:~# lxc-attach -n <containername>
   ```

apt update -y && apt install -y nginx certbot dbus

3. Change the container hostname:

   ```
   HOST:~# lxc-attach -n <containername> -- hostnamectl set-hostname loadbalancer
   ```