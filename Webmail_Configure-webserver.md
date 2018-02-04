<!-- NOTES 
  - Notes here
-->

<!-- GOAL ONE-LINER -->
Configure Nginx for [Rainloop][1] usage.

<!-- RATIONALE -->
Nginx requires specific settings to match Rainloop's way of working. 

## Procedure
<!-- NARRATIVE FORM -->
Have Nginx not refer to the default "It works" directory / page. Provide Nginx with a configuration file to: have it listen on port 80 for all addresses, set the root for the hosted files looking for index or index.php files, make it look in specific places and return a 404 message if unsuccessful, and have PHP deal with the .php scripts found:

<!-- STEP BY STEP -->

1. Disable the Nginx default vhost:
   ```shell
   unlink /etc/nginx/sites-enabled/default
   ```

2. Create the Nginx configuration file:
   ```shell   
   cat << 'EOF' > /etc/nginx/sites-enabled/webmail
   server {
     listen 80 default_server;
     server_name _;

     root /var/www/rainloop;
     index index.php;

     location / {
       try_files $uri $uri/ =404;
     }

     location ~ \.php$ {
       fastcgi_split_path_info ^(.+\.php)(/.+)$;
       fastcgi_pass   unix:/var/run/php/php7.0-fpm.sock;
       include        fastcgi_params;
       fastcgi_param  SCRIPT_FILENAME $request_filename;
     }
   }
   EOF
   ```
3. Restart Nginx:
   ```shell
   service nginx restart
   ```
<!-- REFERENCES -->
[1]:https://www.rainloop.net/