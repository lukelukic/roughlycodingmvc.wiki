## URL

RoughlyCoding provides “Semantic URLs”. To learn more about the term, please visit this [page](https://en.wikipedia.org/wiki/Semantic_URL).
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

### Using pretty URL's

**Every time the page is loaded, some controller and some method will be called. Their names are provided by URL. If they are not, default ones will be called.**

Example:
`http://yourapp.com/somecontroller/somemethod`

_Loaded controller_ - `somecontroller`

_Loaded method_ - `somemethod()`


**If no method is provided, default one will be loaded. Default method is `index()`**

Example:
`http://yourapp.com/somecontroller`

_Loaded controller_ - `somecontroller`

_Loaded method_ - `index()`

**If both, no **method** and no **controller** are provided, **default** ones will be loaded.**

When you install rcframework, default controller is **'wellcome'**. 

> To change it, navigate to `rc/system/config/config.php` and change `$config['default_controller'] = 'yourDefaultController';`


 Example:
`http://yourapp.com`

_Loaded controller_ - `$config['default_controller']`

_Loaded method_ - `index()`

**Passing parameters via URL**
After naming **controller** and **method**, with each next '/' you're sending parameter to controller's method.

Example:

**URL:** `http://yourApp.com/example/person/John/Smith`


`rc/app/Controllers/Example.php`

````php
namespace rc\app\Controllers;

class Example extends Controller 
{
    public funciton index()
    {
        echo 'Wellcome';
    }

    //This method will be loaded
    public function person($firstName, $lastName)
    {
        echo $firstName . ', ' . $lastName; //Output: John, Smith
    }
}

````






