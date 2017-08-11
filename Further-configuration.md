### After initial configuration, you can setup:

**1. Default controller** 

> Default controller is loaded when no controller is provided in URL. By default, it's value is 'wellcome'. When you type www.yourwebsite.com, the **default controller** is called.

Change it: 

`rc/system/config/config.php` 

````php
$config['default_controller'] = "yourDefaultController";
````

**2. Error reporting** 
