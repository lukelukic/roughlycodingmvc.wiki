## Error handling

Roughlycoding framework supports has two types of environment and exception driven error handling.

### Environments
1. Development
2. Production

> **Development**:
 Basically, this is the environment you will be developing in. It will both show and log errors for you.

> **Production**:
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

### Setting up error log files

There are two types of error log files:

1. For development environment
2. For production environment

To setup your error log files, navigate to:

`rc\system\config\error.php`

````php

/*
    Log file for development enviroment
*/
$error['dev_log_file'] = __DIR__ . "/../Logs/error_dev.log";

/*
   Log file for production enviroment
*/
$error['prod_log_file'] = __DIR__ . "/../Logs/error_prod.log";

````

### Production error page

When production environment is used, no error is displayed to final user, instead, errors are logged and **the generic page** is loaded.

Setup your development generic error page:

`rc\system\config\error.php`

````php
/*
    Page to which is user redirected when error occurs in production enviroment.
    Provide a full path to page.
*/
$error['generic_error_page'] = __DIR__ . "/../Errors/Default.php";
````

### Extending and using RcException 

RcException is meant to deal with exceptions. Based on the application's environment, different type of error handling occurs. 

**How to use it**

Usage is pretty simple. Create YourExceptionClass that extends RcException. 

You **MUST** use RcException's __construct() method.

**It expects 2 parameters:**

1. Exception message
2. True/false for mail error support

Example:
`rc\system\Exceptions\NotFoundException.php`

````php

<?php

namespace rc\system\Exceptions;

/*
    This class is used to check existence of:
    Models, libraries and views
    Mail sending is not used, so it's set to false,
    But when called, can be set to true
*/

class NotFoundException extends RcException
{
    public function __construct($file, $mail = false)
    {
        $file = $file . " not found";
        parent::__construct($file, $mail);
    }
}

````

**Mailing errors**

Exceptions marked with $mail = true parameters will be, besides logging in file, sent to an administrator's email address. This only occurs in production environment. 

To set administrator's email address navigate to:
`rc\system\config\error.php`

````php
/*
    Email to whom marked error is sent
*/
$error['admin_email'] = "";
````