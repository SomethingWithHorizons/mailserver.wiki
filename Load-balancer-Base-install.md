1. Create the container:

   ```shell
   # HOST
   lxc-create -n loadbalancer -t download -- -d Debian -r Stretch -a armv7l
   ```
   > _NOTE:_ This command may vary per distro (in this step the [Turris Omnia][1] LXC implementation is used)!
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

<!-- REFERENCES -->
[1][https://omnia.turris.cz/en/]