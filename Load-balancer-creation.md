1. Create the base container
lxc-create -n loadbalancer -t download -- -d Debian -r Stretch -a armv7l