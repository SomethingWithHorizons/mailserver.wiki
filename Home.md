> :warning: _This guide is still work-in-progress! DO NOT USE OPERATIONALLY!_


Welcome to the SWH mailserver wiki! This wiki describes how to install and configure a fully functional [FOSS][1] e-mail server. The instructions on this wiki have been executed using the following two platforms: 

1. [Turris Omnia][2] in combination with [LXC][3] hosting [Debian Stretch][4] instances.
2. [FreeNAS][7] in combination with [iocage][6] hosting [FreeBSD 11.1-RELEASE][5] instances.

If you have little or no experienced with creating your own servers, we advise you to stick to either of these platforms, _but this is by no means mandatory_.

A choice has been made to separate the creation of the platform from the actual creation and configuration of the functional services themselves. Once the platforms have been set up, the functional services can be (and are) described more-or-less platform agnostic. 

All of the pages contain the same basic structure: we open with the chapter rationale, including details about parts that might either confuse, or might differ from your preferences. Finally a set of concrete instructions (split by platform) are provided that will achieve the goal set in the chapter rationale.

> :warning: _The authors of this guide do not accept any liability for any consequence of deploying what is written in this guide. I.e. **USE AT YOUR OWN RISK!**_
> 
> :information_source: _This guide will not explain package choice and simply considers them given_.

<!-- REFERENCES -->
[1]:https://en.wikipedia.org/wiki/Free_and_open-source_software
[2]:https://omnia.turris.cz/en/
[3]:https://linuxcontainers.org/
[4]:https://www.debian.org/releases/stretch/
[5]:https://www.freebsd.org/
[6]:https://github.com/iocage/iocage
[7]:http://www.freenas.org/