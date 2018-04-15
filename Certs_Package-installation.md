Theoretical this can run in any container/server, just make sure that you can access the generated certificates within other containers/servers.

1. pip is a package manager for python (like apt is for debian, npm for nodejs etc)

   ```shell
   apt install curl python-pip
   ```

2. install lexicon package to communicate with the most popular DNS registars; https://github.com/AnalogJ/lexicon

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

4. create the default config directory for dehydrated
   ```shell
   mkdir /etc/dehydrated
   ```