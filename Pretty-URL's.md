## Pretty URL's

RoughlyCoding provides “Semantic URLs”. To learn more about the term, please visit this page.
>It’s basically how your url is strcutured. 

Instead of
`http://example.com/index.php?page=name`

You can use
`http://example.com/name`

### Escaping index.php
By default, your url’s are going to look like this : 
http://yoursite.com/index.php/controller/method

To exclude index.php from url you need to do two things:
1. Navigate to 

`rc/system/Helpers/url.php`
   
````php 
//Change
$config['index'] = "index.php";
//To 
$config['index'] = "";
````

2. Alow mod_rewrite in your **apache** settings and in `.htaccess` file in **root** folder add following:

````
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ index.php/$1 [L]
`````

 