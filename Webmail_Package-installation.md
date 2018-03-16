<!-- NOTES 
  - Notes here
-->

<!-- GOAL ONE-LINER -->
<!-- RATIONALE -->
<!-- NUANCE -->

## Procedure
<!-- NARRATIVE FORM -->

  <!-- Describe the function of each packages within the whole system -->

<!-- STEP BY STEP -->

1. Install supportive packages from the Apt-repositories to have a platform (PHP enabled mailserver) for the webmail client to run on:

   ```shell
   # Install the http(web)server with PHP support
   apt install -y wget unzip nginx php-fpm php-curl php-dom php7.0-sqlite3
   ```

2. Manually download and unpack the Rainloop archive and assign functional user rights to the resulting directory and its contents to install the application:
   ```shell
   # Download the zip archive containing the required files, unzip it, and remove the archive itself:
   wget -O /tmp/rainloop.zip https://www.rainloop.net/repository/webmail/rainloop-community-latest.zip
   unzip -d /var/www/rainloop /tmp/rainloop.zip
   rm /tmp/rainloop.zip

   # Transfer ownership the directory and its contents to the 'www-data' user and 'group':
   chown -R www-data:www-data /var/www/rainloop
   ```

<!-- REFERENCES -->