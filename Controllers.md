## Controllers

Controller is an communication medium for views and models. It calls both models and views, can load libraries, process HTTP requests and generate whole web pages with those assets. 

### Creating controllers 

Your controllers are located in `rc/app/Controllers` folder. To create a controller, You must extend **Controller** class. Besides that, You must provide an **index()** method, since it is a default method called when no method is provided in URL. 

Example :
````php
namespace rc\app\Controllers

class Example extends Controller 
{
    public function index()
    {
        echo 'Hello World!';
    }
}
````

### Loading libraries

There are two types of libraries. **Native libraries** – libraries contained in `rc/system/Libraries` folder and **Vendor libraries**. To call native library, simply use `loadLibrary(“libName”)` method and an instance of that library’s object will be created as a controller’s property.


Example :
````php
namespace rc\app\Controllers

class Example extends Controller 
{
    public function index()
    {
        $this->loadLibrary(‘Library’);
        //Accessing library 
        $this->Library;
    }
}
````

To call **Vendor’s library**, you need to provide Use operator and then create instance of that library. 


Example : 

````php
namespace rc\app\Controllers

use namespace\secondNamespace\Library

class Example extends Controller 
{
    public function index()
    {
         $lib = new Library();
    }
}
````

### Loading models 

To load a **model**, simply use method `loadModel(‘modelName’)` and an instance of that model’s object will be created as a controller’s property. 

Example:

````php
namespace rc\app\Controllers

class Example extends Controller 
{
    public function index()
    {
        $this→loadModel(‘Model’);
        //Accessing model 
        $this->Model;
    }
}
````

### Loading views

To load and show a **view**, simply use `loadView(“viewName”)` method, and the view will be present in your controller’s function. 

If you need to pass **data** to a view, use **associative** array and send it as a **second parameter** in `loadView(‘viewname’, $array)` method. In the view, you will be using **_every array’s key as a separate variable_.**

Example :

`rc/app/Controllers/example.php`

````php 
namespace rc\app\Controllers
class Example extends Controller 
{
    public function index()
    {
         $data[‘key’] = “Value”;
         $this->loadView(‘view’,$data)
    }
}
```` 

`rc/app/Views/view.php`

````php
<div>
<p><?php echo $key; ?>.</p> //Output: Value.
</div>
````

### Full Model View Controller example

Model:

`rc/app/Models/person.php`

````php
namespace rc\app\Models

class Person extends Model 
{
    public function getName()
    { 
         return “Mike”; 
    }
}
````

Controller:

`rc/app/Controllers/example.php`

````php
namespace rc\app\Controllers

class Example extends Controller 
{
     public function index()
     {
          $this->loadModel(‘Person’);
          $data[‘name’] = $this->Person->getName();
           $this->loadView(‘view’,$data); 
     }
}
````

View:

`rc/app/Views/view.php`

````php
<p>Person's name is <?php echo $name; ?> .</p>//Result : Person's name is Mike.
````


