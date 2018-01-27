This guide splits the mail system's in its three main functional services; [mailserver][5], [webmail][6], [proxy server][7]. These subsystems require a platform to be installed on/in. They can be implemented next to each other on a single physical computer. In some (often professional) contexts they are implemented on various different (virtualized) computers. In the context of this guide they are deployed in (kernel sharing) containers _either_ being: [LXC][1] _or_ [FreeBSD jails][2] hosting GNU/Linux (Debian Stretch), in order to save resources.

Once the platforms have been set up though, the functional services deployed in there are ignorant of the "world" outside of the container. From their "perspective" they simply run on GNU/Linux (Debian Stretch). Correspondingly, with the exception of the containerization itself, instructions in this guide are described (container)platform agnostic.

In other words; this guide should be usable for any installation platform from [chapter three onward][8], whether LXC-containers, FreeBSD-jails, or simply a "metal" computer is used as its base, as long as it runs GNU/Linux (Debian Stretch).

> :information_source: _This guide was made using [Turris Omnia][3] and [FreeNAS][4] as its its metal hosts (respectively running: [LXC][1] and [FreeBSD jails][2] hosting GNU/Linux ([Debian Stretch][9])._

<!-- REFERNCES -->
[1]:https://linuxcontainers.org/
[2]:https://www.freebsd.org/doc/handbook/jails.html
[3]:https://omnia.turris.cz/en/
[4]:http://www.freenas.org/
[5]:https://github.com/SomethingWithHorizons/mailserver/wiki/Mailserver
[6]:https://github.com/SomethingWithHorizons/mailserver/wiki/Webmail
[7]:https://github.com/SomethingWithHorizons/mailserver/wiki/Proxy-server
[8]:Mail-server
[9]:https://www.debian.org/