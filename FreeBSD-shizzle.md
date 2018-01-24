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