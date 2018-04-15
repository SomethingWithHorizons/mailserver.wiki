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

4. Obtain the specific API credentials required by your specific DNS registrar:

   > :warning: The method of obtaining the rsa key differs per DNS registrar.
   > > E.g. for TransIP:
   > >
   > > 1. Visit [API key][1],
   > > 2. Generate the key,
   > >    1. Label the key,
   > >    2. Check `☑ Whitelisted IP`,
   > >    3. Provide your IP address.
   > > 3. Store it as `/tmp/transip-api.key`
   > > 4. Convert the file to the dehydrated required RSA format:
   > >    ```shell
   > >    openssl rsa -in /tmp/transip-api.key -out /etc/dehydrated/transip-rsa.key
   > >    ```

5. Edit `/etc/dehydrated/lexicon_hooks.<specific-DNS-registar>.sh` to configure your specific DNS registrar's API settings.

   > :warning: Replace `<specific-dns-registar>` with the name of your specific DNS registar.
   >
   > :warning: Refer to your DNS provider for their specifics.
   > >
   > > E.g. (for TransIP):
   > >
   > > Configure login-credentials and timeout to comply with Transip requirements.
   > > ```diff
   > >  set -e
   > >  set -u
   > >  set -o pipefail
   > >
   > > - export PROVIDER=${PROVIDER:-"cloudflare"}
   > > + export PROVIDER="transip"
   > > + export LEXICON_TRANSIP_USERNAME="<username>"
   > > + export LEXICON_TRANSIP_API_KEY="/etc/dehydrated/transip-rsa.key"
   > >
   > >  lexicon $PROVIDER create ${DOMAIN} TXT --name="_acme-challenge.${DOMAIN}." --content="${TOKEN_VALUE}"
   > >
   > > - sleep 30
   > > + sleep 300
   > > ```
   > > :warning: Replace `<username>` with your TransIP username.

6. Create a new default config in `/etc/dehydrated/config` (using the staging API for testing):
   ```diff
   + # Defining the API endpoint
   + CA="https://acme-staging-v02.api.letsencrypt.org/directory"
   +
   + # Use the new (recommended) DNS-01 challenge implementation (has wildcard supported).
   + CHALLENGETYPE="dns-01"
   +
   + # Tell dehydrated to use the lexicon implementation for automatically managing DNS records
   + HOOK="/etc/dehydrated/lexicon_hooks.<specific-DNS-registar>.sh"
   ```
    > :warning: Replace `<specific-dns-registar>` with the name of your specific DNS registar.

7. Create a list of domains you want request SSL certificates in `/etc/dehydrated/domains.txt`

   ```diff
   + example.org *.example.org
   ```

    > :warning: Replace `example.org` with your domains (add a newline per domain)

8. Register to the staging API of Letsencrypt:
   ```shell
   /usr/local/bin/dehydrated --register --accept-terms
   ```

9. Run the dehydrated script to see if the dehydrated is set up correctly:

   ```shell
   PATH=$PATH:/usr/local/bin dehydrated --cron
   ```
   > :warning: This command will take some time due to the time out on DNS changes.
   >
   > :information_source: Correct operation will return `+ Done!`

10. Edit `/etc/dehydrated/config` to use the production API:

    ```diff
    # Defining the API endpoint
    - CA="https://acme-staging-v02.api.letsencrypt.org/directory"
    + CA="https://acme-v02.api.letsencrypt.org/directory"
    ```
11. Register to the production API of Letsencrypt:
    ```shell
    /usr/local/bin/dehydrated --register --accept-terms
    ```

12. Rerun the dehydrated script to get the wildcard certificates from the production API of Letsencrypt:

    ```shell
    PATH=$PATH:/usr/local/bin dehydrated --cron --force
    ```
    > :warning: This command will take some time due to the time out on DNS changes.

13. Configure crontab for automatic renewal of the certificates by issuing `crontab -e`;
    ```diff
    + @daily bash /usr/local/bin/dehydrated --cron
    ```

[1]:https://www.transip.nl/cp/account/api/