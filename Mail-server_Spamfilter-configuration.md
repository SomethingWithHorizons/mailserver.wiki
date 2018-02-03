1. Set FQDN hostname (subdomain + rootdomain)
```shell
hostnamectl set-hostname mailserver.example.org
```

2. Install required packages for amavisd-new
```shell
# required packages
apt install amavisd-new spamassassin clamav-daemon

# optional packages for better spam detection 
apt install libnet-dns-perl libmail-spf-perl pyzor razor

# optional packages to enable better scanning of attached archive files
apt install arj bzip2 cabextract cpio file gzip lha nomarch pax rar unrar unzip unzoo zip zoo
```