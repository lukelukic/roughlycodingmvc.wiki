### Get Started

Geting files: 

Download **.zip** file and extract it into your server's folder or **clone** it in your local repository.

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

````php
/*
    Your website's ROOT directory.
    Leave empty if your website is in host's root directory.
    If you are using subdirectory, change the parameter to its name    
*/
$config['root'] = ""
````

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

````php

/*
    You're working in localhost, and your project is located in localhost/project.
*/

 $config['base_url'] = 'http://localhost/project/';
 $config['root'] = "project";
````
For all the **dependencies** to work (helpers and style) you **MUST** use composer to load packages from **composer.json** file

### Thats it! You can start developing. 
