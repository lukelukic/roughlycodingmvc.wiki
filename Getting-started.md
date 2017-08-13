### Get Started

Download files using composer: 

````console
$ composer require rcframework/rcframework
````
### After you got the files, there are few things that need configuration and you're ready to code. 

Navigate to : 
````php
rc/system/Helpers/url.php
````

````php
/*
    Set base_url to your website's URL
    Let's say your website is example.com
*/
$config['base_url'] = "http://example.com/"
````

If your website resides inside a subdirectory, in localhost for example, set `$config['root']` to your directory your website is placed in. 

Example : 

````php
/*
    Your website's URL is example.com and it's placed inside PUBLIC_HTML folder, which is your host's root.
*/
 $config['base_url'] = 'http://example.com/';
 $config['root'] = "";
````
> _Dont' forget to put **'/'** at the end of your URL when defining `$config['base_url']`._

Example 2 : 

_You're working in localhost, and your project is located in localhost/project._

````php
 $config['base_url'] = 'http://localhost/project/';
 $config['root'] = "project";
````
### Thats it! You can start developing. 
