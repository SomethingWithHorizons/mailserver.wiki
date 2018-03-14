```shell
apt install git curl openssl dnsutils
git clone -b letsencrypt --recurse-submodules https://github.com/SomethingWithHorizons/mailserver.git /opt/mailserver

# create Letsencrypt account and agree with ToS.
/opt/mailserver/vendor/dehydrated/dehydrated --config /opt/mailserver/letsencrypt/config --register --accept-terms
```