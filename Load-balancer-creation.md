
***
1. Create the base container:

   ```
   lxc-create -n loadbalancer -t download -- -d Debian -r Stretch -a armv7l
   ```

2. Install the required packages:

   ```
   apt install nginx certbot
   ```