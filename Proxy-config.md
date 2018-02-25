`/etc/nginx/letsencrypt_params`
```
location ^~ /.well-known {
    default_type "text/plain";
    root /usr/local/www/letsencrypt;
}
```