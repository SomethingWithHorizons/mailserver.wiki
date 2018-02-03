1. Set FQDN hostname (subdomain + rootdomain)
```shell
hostnamectl set-hostname mailserver.example.org
```

2. Install required packages for amavisd-new
```shell
apt install amavisd-new spamassassin clamav-daemon
apt install libnet-dns-perl libmail-spf-perl pyzor razor
apt install arj bzip2 cabextract cpio file gzip lha nomarch pax rar unrar unzip unzoo zip zoo
```