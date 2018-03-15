```shell
apt install curl

curl https://get.acme.sh | sh

# create Letsencrypt account and agree with ToS.
/opt/mailserver/vendor/dehydrated/dehydrated --config /opt/mailserver/letsencrypt/config --register --accept-terms
```