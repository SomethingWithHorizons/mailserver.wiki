This guide separates the mail system's functional services (i.e. [mailserver][5], [webmail][6], [proxy server][7]). These various subsystems require a platform to be installed on/in.

They can be implemented on a single physical computer. In some (often professional) contexts they are implemented on various different physical computers, or virtualized machines.

In the context of this guide they deployed in containers being either: [LXC][1] or [FreeBSD jails][2]

> :information_source: _This guide is [Turris Omnia][3] and [FreeNAS][4] compatible (a.o.)._

<!-- REFERNCES -->
[1]:https://linuxcontainers.org/
[2]:https://www.freebsd.org/doc/handbook/jails.html
[3]:https://omnia.turris.cz/en/
[4]:http://www.freenas.org/
[5]:https://github.com/SomethingWithHorizons/mailserver/wiki/Mailserver
[6]:https://github.com/SomethingWithHorizons/mailserver/wiki/Webmail
[7]:https://github.com/SomethingWithHorizons/mailserver/wiki/Proxy-server
