```shell
apt install  make ca-certificates less git vim devscripts debhelper \
  dpkg-dev cmake libevent-dev libglib2.0-dev libgmime-2.6-dev libpcre3-dev \
  libssl-dev libcurl4-openssl-dev libsqlite3-dev perl libopendkim-dev \
  libmilter-dev bison flex libmagic-dev git ragel libfann-dev libjemalloc-dev libmemcached-dev ragel libicu-dev
```

```shell
git clone --recursive https://github.com/vstakhov/rspamd.git

mkdir rspamd.build
cd rspamd.build

cmake ../rspamd
```

