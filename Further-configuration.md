### After initial configuration, you can setup:

**1. Default controller** 

Default controller is loaded when no controller is provided in URL. By default, it's value is 'wellcome'. When you type www.yourwebsite.com, the **default controller** is called.

Change it: 

`rc/system/config/config.php` 

````php
$config['default_controller'] = "yourDefaultController";
````

**2. Error reporting** 

By default, error reporting is set to 'E_ALL'. If you're not familiar with php's error reporting levels, please visit [this page](http://php.net/manual/en/function.error-reporting.php).

Change it: 

`rc/system/config/config.php` 

````php
error_reporting(E_LEVEL);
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