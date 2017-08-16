### After initial configuration, you can setup:

**1. Default controller** 

Default controller is loaded when no controller is provided in URL. By default, it's value is 'wellcome'. When you type www.yourwebsite.com, the **default controller** is called.

Change it: 

`rc/system/config/config.php` 

````php
$config['default_controller'] = "yourDefaultController";
````

**2. Setting up the environment** 

There are two types of environments
1. ****Development****
2. **Production**

**Development**:
 Basically, this is the environment you will be developing in. It will both show and log errors for you.

**Production**:
This environment is meant to be used when your application is published. Errors will still be logged, but the user will not be notified about them.

Change it: 

`rc/system/config/config.php` 

````php

/*
   Environment types:
   DEV - for development
   PROD - for production

   By default, it's setup for development.
*/

$config['environment'] = DEV;
````

**3. Loading helpers**

> Helpers are designed to help You write less code, improve accessibility, improve coding experience etc. See our full helper guide [here](https://github.com/lukelukic/roughlycodingmvc/wiki/Helpers). 

Include helpers in your configuration: 

`rc/system/config/config.php` 

````php
$helpers = array('session', 'whoops', 'monolog');
````


**4. Configuring database**

> To work with database, we decided to use an awesome [Medoo framework](https://medoo.in/). See our database guide [here](https://github.com/lukelukic/roughlycodingmvc/wiki/Database).

Setup your database parameters:

`rc/system/config/database.php` 

````php
$dbConfig = [
	// required
	'database_type' => 'mysql',
	'database_name' => 'yourDbname',
	'server' => 'yourDbHost',
	'username' => 'yourDbUsername',
	'password' => 'yourDbPassword',
];
````
> Those parameters are required. [Medoo](https://medoo.in/) provides much more. To find out what you can do with [Medoo framework](https://medoo.in/) visit their [documentation](https://medoo.in/doc).