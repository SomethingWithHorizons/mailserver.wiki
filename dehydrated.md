Theoretical this can run in any container, just make sure that you can access the generated certificates within other containers/servers.

1. pip is a package manager for python (like apt is for debian, npm for nodejs etc)

   ```shell
   apt install curl python-pip
   ```

2. install lexicon package to communicate with the most popular DNS registars; https://github.com/AnalogJ/lexicon

   ```shell
   pip install dns-lexicon
   ```

   > :bulb: Make sure that `/usr/local/bin` is part of PATH. If not you can add `export PATH=$PATH:/usr/local/bin` to you `~/.bashrc`
   >
   > some providers (like Route53 and TransIP) require additional dependencies. You can install provider specific dependencies separately:
   > ```shell
   > pip install dns-lexicon[transip]
   > ```

3. download the latest version of dehydrated to manage letsencrypt certificates (an alternative to, the more commonly known, certbot)

   ```shell
   curl https://raw.githubusercontent.com/lukas2511/dehydrated/v0.6.1/dehydrated -o /usr/bin/dehydrated
   chmod u+x /usr/bin/dehydrated
   ```

4. create the default config directory for dehydrated
   ```shell
   mkdir /etc/dehydrated
   ```

5. download the hooks file containing the lexicon implementation
   ```shell
   curl https://raw.githubusercontent.com/AnalogJ/lexicon/master/examples/dehydrated.default.sh -o /etc/dehydrated/lexicon_hooks.sh
   chmod u+x /etc/dehydrated/lexicon_hooks.sh
   ```

6. increase the sleep duration by editing `/etc/dehydrated/lexicon_hooks.sh`:
   ```diff
   - sleep 30
   + sleep 300
   ```

   > :bulb: Check with your registar how long it takes to apply the DNS changes.


7. create a new default config in (/etc/dehydrated/config)
   ```diff
   + # The staging API endpoint is selected here. Enable the other CA directive when everything is working as expected
   + CA="https://acme-staging-v02.api.letsencrypt.org/directory"
   + #CA="https://acme-v02.api.letsencrypt.org/directory"
   +
   + # Use the new (recommended) DNS-01 challenge implementation (has wildcard supported).
   + CHALLENGETYPE="dns-01"
   +
   + # Tell dehydrated to use the lexicon implementation for automatically managing DNS records
   + HOOK="/etc/dehydrated/lexicon_hooks.sh"
   ```

8. Create a list of domains you want request SSL certificates in `/etc/dehydrated/domains.txt`
   ```diff
   + #example.org *.example.org
   + #example.com *.example.com
   ```

9. register your device with letsencrypt
   ```shell
   dehydrated --register --accept-terms
   ```

10. Create a new userscript (e.g. ~/letsencrypt.sh)
    ```diff
    + #!/bin/bash 
    +
    + # For other implementations, please check out https://github.com/AnalogJ/lexicon
    + export PROVIDER="transip"
    + export LEXICON_TRANSIP_USERNAME="username"
    + export LEXICON_TRANSIP_API_KEY="/etc/dehydrated/transip-rsa.key"
    +
    + dehydrated --cron
    ```
    > :bulb: For TransIP you'll have to convert to [API key][1] to a proper RSA format, this can be done with:
    > ```shell
    > openssl rsa -in transip-api.key -out /etc/dehydrated/transip-rsa.key
    > ```

11. If everything is working as expected at the userscript to your crontab (`crontab -e`) for automatic renewal;
    ```diff
    + @daily bash ~/letsencrypt.sh
    ```

[1]:https://www.transip.nl/cp/account/api/
