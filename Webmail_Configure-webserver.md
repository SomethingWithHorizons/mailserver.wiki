```shell
cat << 'EOF' > /etc/nginx/sites-enabled/webmail
server {
  listen 80;
  server_name webmail.example.org;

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
> Change `webmail.example.org`