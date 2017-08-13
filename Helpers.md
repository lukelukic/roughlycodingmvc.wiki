## Helpers

Basically, helpers are invented to help You with your coding experience. They can help you either to write less code, improve accessibility etc. 

> All helpers work **globaly**!

To load **helper** in your application, navigate to:

`rc/system/config/config.php`

````php
/*
    In $helpers array list all the helpers you want to use
*/
$helpers = array('session','whoops','request','monolog');
````

> For all helpers to work, You **MUST** pull all the dependencies defined by **composer.json** file

Currently, there are 5 available **helpers**:
1. _URL_
2. _Session_
3. _Monolog_
4. _Whoops_
5. _Request_

### URL

URL helper is designed to help you with URL handling. It is the only helper that is by default included into framework. It's parameters You have set up when you configured your framework's instance. 

Available functions:
````php
function baseUrl() // returns your application's url address (http://yourapp.com)
function currentUrl() //returns current URL 
function previousUrl() //if exists, returns previous URL, else returns false
function recirect($url) //redirects user to provided URL
function rootDir() //returns your root directory 
````

### Session

Session helper is created to help you with **session** manipulation.

````php
function sessAdd($key, $value) //Creates session with provided $key and $value
function sessAddBatch($array) //Expects assoc array, crates session from each record with provided $key and $value
function sessGet($key) //if exists, returns value from session's provided $key, else returns false
function sessKill($key = null) //If provided $key, unsets value on provided $key, else kills entire session
function flash($key, $value = null)
/*
    The idea behind 'flash' function is to provide data that lasts until 2 redirects occur.
    Basically to make it easier to send data to the next page. 
    There are two scenarios of its usage:
    1. flash($key, $value);
        Sets $value on $key for usage on the next page.
    2. flash($key);
       If exists, returns value on provided $key, else returns false
*/
````
Examples using URL and Session helpers:

`rc/app/Controllers/example.php`

````php

namespace rc\app\Controllers

class Example extends Controller 
{

    public function index()
    {   
        sessAdd('user','Luke');
        $sessionArray = array(
        'id' => '5',
        'role' => 'admin'
        );
        sessAddBatch($sessionArray);
        flash('flashExample', 'flashData');
        redirect(baseUrl() . 'example/data');
    }

    public function data()
    {
        echo sessGet('user'); //Output: Luke
        echo sessGet('role'); //Output: admin
        echo flash('flashExample'); //Output: flashData
    }

}

````

### Monolog

Error or custom logging, writing logs to files or databases - you decide. To be able to do that, we choose to use powerful [Monlog](https://github.com/Seldaek/monolog) library. Currently, it contains only a tiny bit of its available usage. Until we manage it, feel free to change it yourself by changing `rc/system/Helpers/monolog.php`.

By default, there are **three files** containing all of your logs.

> All error levels are included by default.

1. `rc/system/Logs/error.log` - file containing only error messages
2. `rc/system/Logs/all.log` - file containing all reporting levels (E_NOTICE, E_ERROR, E_WARNING)
3. `rc/system/Logs/usage.log` - file containing logs crated by logInfo() function 

Available functions:
````php
function logInfo($message) // logs your $message in rc/system/Logs/usage.log
````

### Whoops

With Whoops error handling was never easier! Besides beautiful GUI, it provides incredibly detailed error tracking along with all environmental variables. To find out more about [Whoops](https://github.com/filp/whoops) visit this [page](https://github.com/filp/whoops).

Native PHP error message: 

![native](http://i.imgur.com/ij81mYK.png)

Error handling using Whoops:

![whoops](http://i.imgur.com/g7AzSN8.png)

### 5. Request

Request is a simple helper that comes in handy when working with **superglobal** $_GET, $_POST or $_REQEST variables. It has 3 simple functions that return value from one of mentioned 3 superglobal variable's key or false if provided key does not exist. 

Available functions:
````php
function post($key) // returns $_POST[$key] or false 
function get($key) // returns $_GET[$key] or false 
function request($key) // returns $_REQUEST[$key] or false 
````