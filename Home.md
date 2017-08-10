# Welcome to the roughlycodingmvc wiki!

RoughlyCoding is based on MVC pattern. To learn more about MVC pattern , visit this [link](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller). 

What you can expect : 
* Lightweight PHP framework weighting only 1.1mb
* Completely free
* PSR 1,2 and 4 coding standards
* Medoo database framework
* Whoops error handler
* Monolog logs
* Easy library loading, both vendor and native
* Pretty URL's
* Valitron input validation library

### Get Started

Download files using composer: 

````console
$ composer require rcframework/rcframework
````

Or download files manually. After you got the files, there are few things that need configuration and you're ready to code. 

Navigate to : 
````php
rc/system/Helpers/url.php
````

Edit `$config['base_url']` to your website's URL. 

If your website resides inside a subdirectory, like in localhost, edit `$config['root']` to your directory your website is placed in. 

Example : 

_Your website's URL is example.com and it's placed inside PUBLIC_HTML folder, which is your host's root._

````php
 $config['base_url'] = 'http://example.com/';
 $config['root'] = "";
````
> _Dont' forget to put **/** at the end of your URL when defining `$config['base_url']`._

Example 2 : 

_You're working in localhost, and your project is located in localhost/project._

````php
 $config['base_url'] = 'http://localhost/project/';
 $config['root'] = "project";
````
### Thats it! You can start developing. 
