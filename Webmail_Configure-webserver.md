```shell
# Disable the nginx installed default vhost
unlink /etc/nginx/sites-enabled/default

# Create the required configuration file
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