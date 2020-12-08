Some quick setup/troubleshooting tips:
----------------------------------------
----------------------------------------


- First, you're going to want to follow the Snipe-IT installation [guide](https://snipe-it.readme.io/docs/installation) in their documentation, it has all of the basic steps for installation
- Make sure you use one of their suggested server hosts, I tried to use XAMPP initially but it didn't agree with MariaDB so I switched to WAMP using mySQL and it worked much better. They also recommend IIS if you prefer that.
- Composer can be finicky so make sure it's up to date
- In your .env file make sure you make the APP_URL field the exact URL that you are hosting it on and it matches how you configure WAMP
- Also, make sure you create a database user that matches the user and password in your .env and that the user has all permissions
- Make sure you configure your virtual host to your desired URL, if the address just takes you to the WAMP welcome screen this is what you need to do to have it direct to snipe-IT



- Also, you'll want to upgrade your laravel version, the old version was causing issues with some pages, use this [guide](https://laravel.com/docs/6.x/upgrade)  and then run ```composer update``` to finish the upgrade, make sure your PHP version is also updated, it may give some errors about not meeting version requirements when they actually do, mine worked even with the warning


