> :warning: _This guide is still work-in-progress! DO NOT USE OPERATIONALLY!_


Welcome to the SWH mailserver wiki! This wiki describes how to install and configure a fully functional [FOSS][1] e-mail server. The instructions on this wiki have been executed using the following two platforms: 

1. [Turris Omnia][2] in combination with [LXC][3] hosting [Debian Stretch][4] instances.
2. [FreeNAS][7] in combination with [iocage][6] hosting [FreeBSD 11.1-RELEASE][5] instances.

If you are inexperienced with creating your own servers, we advise you to stick to either of these platforms, _but this is by no means mandatory_.

As we value platform agnostic documentation in an effort to maximize usefulness, the deliberate choice has been made to separate the creation of the platform on which the functional services will run, and the actual creation and configuration of the functional services themselves. In practice, the platform choice only matters for setting up the platforms themselves. Once the platforms have been set up, the functional services can be (and are) described more-or-less platform agnostic. 

For readability purposes, we try to have all of the pages contain the same basic structure: we open with a short explanation about what we try to achieve in the chapter, why it is needed and why we chose a specific approach. Details about the subsequent actions being executed are provided and we try and describe the parts that might either confuse, or might differ based on your own preferences. 

Finally a set of literal instructions (per supported platform) are provided that will achieve the goal set in the first part of the chapter. The instructions are provided in code blocks, with comments explaining what action we are achieving. Assuming your desired setup is identical to ours, the use of quote blocks enables literal copy-pasting of the command into the appropriate system. If you want to deviate from our suggested setup, the information provided in the second part of the chapter should provide enough information to adjust the commands to your personal needs.

> :warning: _This guide will not explain why specific software packages are chosen, but simply considers them as a given_


<!-- REFERENCES -->
[1]:https://en.wikipedia.org/wiki/Free_and_open-source_software
[2]:https://omnia.turris.cz/en/
[3]:https://linuxcontainers.org/
[4]:https://www.debian.org/releases/stretch/
[5]:https://www.freebsd.org/
[6]:https://github.com/iocage/iocage
[7]:http://www.freenas.org/