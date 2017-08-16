### Get Started

Geting files: 

Download **.zip** file and extract it into your server's folder or **clone** it in your local repository.

### After you got the files, there are few things that need configuration and you're ready to code. 

Navigate to : 
````php
rc/system/config/config.php
````

````php
/*
    Set base_url to your website's URL
    Let's say your website is example.com
*/
$config['base_url'] = "http://example.com/"
````
Localhost example:


````php
$config['base_url'] = "http://localhost/subdirectory/"
````

> _Dont' forget to put **'/'** at the end of your URL when defining `$config['base_url']`._

For all the **dependencies** to work (helpers and style) you **MUST** use composer to load packages from **composer.json** file!

### Thats it! You can start developing. 
