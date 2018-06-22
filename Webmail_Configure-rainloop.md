1. Login to: `http://webmail.example.org/?admin` using the default credentials: `admin`/`12345` to go the the webmail client's configuration settings.
   > :bulb: **TIP:** It is recommended to change the default administration credentials!

2. Navigate to `Domains` to be able to add your domain:

   ![image](https://user-images.githubusercontent.com/6718345/37546420-0fcbc2f0-296d-11e8-929a-ee9776ffdd80.png)

3. Click the `[+ Add Domain]` button to fill out the Domain-addition form:

   ![image](https://user-images.githubusercontent.com/6718345/37544532-9465bf8c-2965-11e8-8951-2b41427c6d6d.png)

5. Click the `Sieve configuration` link, on the bottom-left of the form, to fill out the 'SIEVE' configuration settings form:

   <!-- ![image](https://user-images.githubusercontent.com/6718345/37544610-ce5e60ae-2965-11e8-87bb-4cb00917124c.png) -->
   ![image](https://user-images.githubusercontent.com/6718345/37545143-f94241e4-2967-11e8-8fc8-4a1816388899.png)

7. Click the `[+ Add]` button on the bottom-right.

2. Navigate to `Contacts` to enable and configure its settings:

   ![image](https://user-images.githubusercontent.com/6718345/37546653-14b77dda-296e-11e8-99c2-6f95497387e1.png)

> :bulb: **TIP:** In order to troubleshoot one could turn on logging in: `/var/www/rainloop/data/_data_/_default_/configs/application.ini` and:
> ```diff
> ; Enable logging
> - enable = Off
> + enable = On
> ```
> Which will then store logs in: `/var/www/rainloop/data/_data_/_default_/logs/`.