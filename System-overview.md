![Top level system overview](https://media.discordapp.net/attachments/404696756840824832/406218268656009217/unknown.png)
- Proxyserver: \<function here>,
- Mailserver: \<function here>,
- Webserver: \<function here>,
- Webserver: \<function here>.

These systems require a platform to be implemented on/in. Of course they can all been implemented on a single physical computer. In some (often professional) contexts they are implemented on various different physical computers. But in our context we choose to implement them in containers running on (possibly one or multiple hosts):
- [LXC-creation][1]
- [FreeBSD-jail-creation][2]

<!-- REFERNCES -->
[1]:https://github.com/SomethingWithHorizons/mailserver/wiki/LXC-creation
[2]:https://github.com/SomethingWithHorizons/mailserver/wiki/FreeBSD-jail-creation