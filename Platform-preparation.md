This guide splits up the mail server system in three subsystems. Each represents a functional service. A [mailserver][5] to send/receive and store e-mail, a [webmail server][6] to serve a front-end client to end-users, [proxy server][7] to centrally maintain SSL certificates (a.o. things) for the various servers on the network.

These subsystems require a platform to be installed on. They can be implemented next to each other on a single physical computer. In some (often professional) contexts they are implemented on various different (virtualized) computers. In the context of this guide they are deployed in (kernel sharing) containers in order to save resources.

Once the platforms have been set up though, the functional services deployed in there are ignorant of the fact that they are being hosted in a containerized fashion. From their "perspective" they simply run on a networked GNU/Linux (Debian Stretch) machine. Correspondingly, with the exception of the containerization itself, instructions in this guide are described deployment-platform agnostic. In other words; this guide should be usable for any installation platform from [chapter three onward][8], whether LXC-containers, FreeBSD-jails, or simple "metal" computers are used for deployment, as long as they run GNU/Linux (Debian Stretch).

> :information_source: _This guide was made using both a [Turris Omnia][3] and a [FreeNAS][4] device as a the mail server's metal hosts, respectively running: [LXC][1] and [FreeBSD jails][2] as deployment platforms, each hosting a GNU/Linux ([Debian Stretch][9] operating system)._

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