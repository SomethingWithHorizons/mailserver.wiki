Welcome to the SWH mailserver wiki!

This wiki describes how to install and configure a fully functional personal e-mail server using Free and Open Source Software ([FOSS][1]). Completing it should provide you with a system that should be able to host a couple of your friends and/or family members, or maybe even a small company.

If you have little or no experience with creating your own servers, its advisable to stay close to the hardware that was used to write this guide (to prevent unexpected quirks of your specific context that are not necessarily covered by this guide). This is by no means mandatory nor necessary though if you know what you are doing, as the used setup is fairly generic. The instructions described in this wiki have been executed using the following platforms:

1. [Turris Omnia][2] in combination with [LXC][3] hosting [Debian Stretch][4] instances.
2. [FreeNAS][7] in combination with [iocage][6] hosting [FreeBSD 11.1-RELEASE][5] instances.

The instruction pages follow a simple structure: They start with the goal of the page and its rationale, possibly followed by explanations of parts that may be confusing, ending with the set of concrete instructions to execute in order to achieve the goal set in the chapter rationale.

> :warning: _**WORK IN PROGRESS** This guide contains untested draft pages, includes mistakes, and is still subject to heavy change!_
>
> :warning: _**USE AT YOUR OWN RISK** This guide comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law. The authors of this guide do not accept any liability for any possible consequence of deploying what is written in this guide!_


<!-- REFERENCES -->
[1]:https://en.wikipedia.org/wiki/Free_and_open-source_software
[2]:https://omnia.turris.cz/en/
[3]:https://linuxcontainers.org/
[4]:https://www.debian.org/releases/stretch/
[5]:https://www.freebsd.org/
[6]:https://github.com/iocage/iocage
[7]:http://www.freenas.org/