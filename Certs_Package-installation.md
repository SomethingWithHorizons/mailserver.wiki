Install the packages required to create and manage the wildcard certificates.

1. Install pip to have a package manager for python (like apt for Debian, npm for Nodejs, etc):

   ```shell
   apt install curl python-pip
   ```

2. Install lexicon to communicate with the most popular DNS registars; https://github.com/AnalogJ/lexicon

   ```shell
   pip install dns-lexicon
   ```

   > :bulb: Make sure that `/usr/local/bin` is part of PATH.
   >
   > :warning: Some providers (like Route53 and TransIP) require additional dependencies. You can install provider specific dependencies separately:
   > ```shell
   > pip install dns-lexicon[transip]
   > ```

3. download the latest version of dehydrated to manage letsencrypt certificates (an alternative to, the more commonly known, certbot)

   ```shell
   curl https://raw.githubusercontent.com/lukas2511/dehydrated/master/dehydrated -o /usr/local/bin/dehydrated
   chmod u+x /usr/local/bin/dehydrated
   ```

[1]:https://www.transip.nl/cp/account/api/