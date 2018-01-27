This guide splits the mail system's in its three main functional services; [mailserver][5], [webmail][6], [proxy server][7]. These various subsystems require a platform to be installed on/in.

They can be implemented next to each other on a single physical computer. In some (often professional) contexts they are implemented on various different (virtualized) computers.

In the context of this guide they are deployed in containers _either_ being: [LXC][1] _or_ [FreeBSD jails][2]

> :information_source: _This guide is [Turris Omnia][3] and [FreeNAS][4] compatible (a.o.)._

<!-- REFERNCES -->
[1]:https://linuxcontainers.org/
[2]:https://www.freebsd.org/doc/handbook/jails.html
[3]:https://omnia.turris.cz/en/
[4]:http://www.freenas.org/
[5]:https://github.com/SomethingWithHorizons/mailserver/wiki/Mailserver
[6]:https://github.com/SomethingWithHorizons/mailserver/wiki/Webmail
[7]:https://github.com/SomethingWithHorizons/mailserver/wiki/Proxy-server
