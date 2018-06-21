## [Password customization plugin](https://github.com/RainLoop/rainloop-webmail/tree/master/plugins/change-password-custom-sql)

### Install the plugin:

1. Create a directory for the plugin files:
   ```
   mkdir /var/www/rainloop/data/_data_/_default_/plugins/change-password-custom-sql
   ```
2. Change path into the directory:
   ```
   cd /var/www/rainloop/data/_data_/_default_/plugins/change-password-custom-sql
   ```
2. Download the files into the directory:
   ```
   wget https://raw.githubusercontent.com/RainLoop/rainloop-webmail/master/plugins/change-password-custom-sql/ChangePasswordCustomSqlDriver.php
   wget https://raw.githubusercontent.com/RainLoop/rainloop-webmail/master/plugins/change-password-custom-sql/LICENSE
   wget https://raw.githubusercontent.com/RainLoop/rainloop-webmail/master/plugins/change-password-custom-sql/README
   wget https://raw.githubusercontent.com/RainLoop/rainloop-webmail/master/plugins/change-password-custom-sql/README.md
   wget https://raw.githubusercontent.com/RainLoop/rainloop-webmail/master/plugins/change-password-custom-sql/VERSION
   wget https://raw.githubusercontent.com/RainLoop/rainloop-webmail/master/plugins/change-password-custom-sql/index.php
   ```
3. Change ownership of the folder and its contents to the user that runs Rainloop's webserver:
   ```
   chown -R www-data:www-data /var/www/rainloop/data/_data_/_default_/plugins/change-password-custom-sql
   ```

### Configure Rainloop to use the plugin

1. Log into Rainloops admin panel `https://rainloop.example.com/?admin#/plugins`.

   <img width="644" alt="rainloop_admin-panel" src="https://user-images.githubusercontent.com/6718345/41741424-58a945cc-759b-11e8-9322-59743372dc7e.png">

    1. Navigate to **Plugins** (left menu-column).
    2. Check the general `☑ Enable plugins` option if not checked already.
    3. Check the specific `change-password-custom-sql ☑`

2. Click on the Plugin: `change-password-custom-sql` to be presented with its configurational options:

   <img width="496" alt="2018-06-21 21_57_29-rainloop webmail" src="https://user-images.githubusercontent.com/6718345/41743355-d194ca06-75a0-11e8-9810-6147fef096d8.png">

   1. Fill out the first five fields with the information also used in the 'Update password' section of the [manual (cli based) user-management](https://github.com/SomethingWithHorizons/mailserver/wiki/User-Management) .
   2. Fill out the last field with the SQL statement:
 
      ```
      UPDATE :table SET password = CONCAT('{SHA512-CRYPT}', ENCRYPT(':newpass', CONCAT('$6$', SUBSTRING(SHA(RAND()), -16)))) WHERE domain = ':domain' AND username = ':username'
      ```