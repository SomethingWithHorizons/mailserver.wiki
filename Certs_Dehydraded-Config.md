Configure dehydrated to create and maintain wildcard certificates for the mailserver and proxyserver to use. 

1. Create a directory to be used as Dehydrated's default:
   ```shell
   mkdir /etc/dehydrated
   ```

5. Download THE DEFAULT lexicon implementation hook file USED FOR DNS API communication: 
   ```shell
   curl https://raw.githubusercontent.com/AnalogJ/lexicon/master/examples/dehydrated.default.sh -o /etc/dehydrated/lexicon_hooks.reference.sh
   ```

6. Copy the default hook file and take ownership of the copy to enable specific DNS registrar (e.g. `transip`) API configuration:
   ```shell
   cp /etc/dehydrated/lexicon_hooks.reference.sh /etc/dehydrated/lexicon_hooks.<specific-DNS-registar>.sh
   chmod u+x /etc/dehydrated/lexicon_hooks.<specific-DNS-registar>.sh
   ```

    > :warning: Replace `<specific-dns-registar>` with the name of your specific DNS registar.

3. Edit `/etc/dehydrated/lexicon_hooks.<specific-DNS-registar>.sh` to configure your specific DNS registrar's API settings:

   > Refer to your DNS provider for more information for their specifics. E.g. (for TransIP):
   > ```diff
   >  set -e
   >  set -u
   >  set -o pipefail
   >
   > - export PROVIDER=${PROVIDER:-"cloudflare"}
   > + export PROVIDER="transip"
   > + export LEXICON_TRANSIP_USERNAME="username"
   > + export LEXICON_TRANSIP_API_KEY="/etc/dehydrated/transip-rsa.key"
   > ```   

   > :warning: **WARNING**:Replace the information above with your DNS registar specific specifics.


   ```diff
     lexicon $PROVIDER create ${DOMAIN} TXT --name="_acme-challenge.${DOMAIN}." --content="${TOKEN_VALUE}"

   - sleep 30
   + sleep 300
   ```

   > :warning: Check with your registar how long it takes to apply the DNS changes.
   >

   > :warning: For TransIP you'll have to convert to [API key][1] to a proper RSA format, this can be done with:
   > ```shell
   > openssl rsa -in transip-api.key -out /etc/dehydrated/transip-rsa.key
   > ```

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
   + HOOK="/etc/dehydrated/lexicon_hooks.transip.sh"
   ```

8. Create a list of domains you want request SSL certificates in `/etc/dehydrated/domains.txt`
   ```diff
   + #example.org *.example.org
   + #example.com *.example.com
   ```

9. register your device with letsencrypt
   ```shell
   /usr/local/bin/dehydrated --register --accept-terms
   ```

11. If everything is working as expected at the userscript to your crontab (`crontab -e`) for automatic renewal;
    ```diff
    + @daily bash /usr/local/bin/dehydrated --cron
    ```

[1]:https://www.transip.nl/cp/account/api/