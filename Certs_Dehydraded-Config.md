Configure dehydrated to create and maintain wildcard certificates for the mailserver and proxyserver to use. 

1. Create a directory to be used as Dehydrated's default:
   ```shell
   mkdir /etc/dehydrated
   ```

2. Download THE DEFAULT lexicon implementation hook file USED FOR DNS API communication: 
   ```shell
   curl https://raw.githubusercontent.com/AnalogJ/lexicon/master/examples/dehydrated.default.sh -o /etc/dehydrated/lexicon_hooks.reference.sh
   ```

3. Copy the default hook file and take ownership of the copy to enable specific DNS registrar (e.g. `transip`) API configuration:
   ```shell
   cp /etc/dehydrated/lexicon_hooks.reference.sh /etc/dehydrated/lexicon_hooks.<specific-DNS-registar>.sh
   chmod u+x /etc/dehydrated/lexicon_hooks.<specific-DNS-registar>.sh
   ```

    > :warning: Replace `<specific-dns-registar>` with the name of your specific DNS registar.

4. Edit `/etc/dehydrated/lexicon_hooks.<specific-DNS-registar>.sh` to configure your specific DNS registrar's API settings:

   > Refer to your DNS provider for their specifics. E.g. (for TransIP):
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

5. Edit `/etc/dehydrated/lexicon_hooks.<specific-DNS-registar>.sh` to configure the timeout needed for your DNS registrar to apply the DNS changes:

   ```diff
     lexicon $PROVIDER create ${DOMAIN} TXT --name="_acme-challenge.${DOMAIN}." --content="${TOKEN_VALUE}"

   - sleep 30
   + sleep 300
   ```

   > :warning: Check with your registrar how long it takes to apply the DNS changes.

6. Obtain the specific API credentials required by your specific DNS registrar:

   > :warning: The method of obtaining the rsa key differs per DNS registrar. E.g. for TransIP:
   > Visit [API key][1], generate the key, store it as `/tmp/transip-api.key` and convert it using:
   > ```shell
   > openssl rsa -in /tmp/transip-api.key -out /etc/dehydrated/transip-rsa.key
   > ```

7. Create a new default config in `/etc/dehydrated/config`:
   ```diff
   + # The staging API endpoint is selected here. Enable the other CA directive when everything is working as expected
   + CA="https://acme-staging-v02.api.letsencrypt.org/directory"
   + #CA="https://acme-v02.api.letsencrypt.org/directory"
   +
   + # Use the new (recommended) DNS-01 challenge implementation (has wildcard supported).
   + CHALLENGETYPE="dns-01"
   +
   + # Tell dehydrated to use the lexicon implementation for automatically managing DNS records
   + HOOK="/etc/dehydrated/lexicon_hooks.<specific-DNS-registar>.sh"
   ```
    > :warning: Replace `<specific-dns-registar>` with the name of your specific DNS registar.

8. Create a list of domains you want request SSL certificates in `/etc/dehydrated/domains.txt`

   ```diff
   + #example.org *.example.org
   + #example.com *.example.com
   ```

    > :warning: Replace `example.org` and `example.com` with your domains.

9. register your device with letsencrypt
   ```shell
   /usr/local/bin/dehydrated --register --accept-terms
   ```

10. Check if everything is working as expected.

11. Configure crontab (`crontab -e`) for automatic renewal of the certificates;
    ```diff
    + @daily bash /usr/local/bin/dehydrated --cron
    ```

[1]:https://www.transip.nl/cp/account/api/