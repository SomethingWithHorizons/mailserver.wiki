Install the packages required to create and manage the wildcard certificates.

1. Install pip to have a package manager for python (like apt for Debian, npm for Nodejs, etc):

   ```shell
   apt install curl python-pip
   ```

2. Install lexicon to enable [DNS registar][2] communication:

   ```shell
   pip install dns-lexicon
   ```

   > :warning: Ensure `/usr/local/bin` is part of your PATH.

3. Install provider specific dependencies should this be necessary

   > Refer to your DNS provider for more information on what exactly is required. E.g.:
   > ```shell
   > pip install dns-lexicon[transip]
   > ```

3. Download dehydrated to enable letsencrypt certificate management

   ```shell
   curl https://raw.githubusercontent.com/lukas2511/dehydrated/master/dehydrated -o /usr/local/bin/dehydrated
   chmod u+x /usr/local/bin/dehydrated
   ```

   > :information_source: Dehydraded is a more versatile alternative to, the more common, Certbot.

[1]:https://www.transip.nl/cp/account/api/
[2]:https://github.com/AnalogJ/lexicon