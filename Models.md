## Models

The Model represents data structure. It basically provides data for your application and can be designed in two ways: 
1. To work with database
2. To provide data outside of database’s scope

### Database Model

To create a model that works with database, Your newly created model must extend '**DbModel**'. After extending **DbModel** you are bound to override 4 methods : 

* insertIntoDb()
* deleteFromDb()
* updateInDb()
* selectOne()

> This ensures basic database usage. Besides those four, you can create anything you like. If you don’t want to use database or don’t need to override thos methods, you can extend basic **Model**.

### Creating models

Your models are located in `rc/app/Models`

**Every model MUST include it’s namespace and extend one of two available core models (DbModel or Model).**

Example: 

````php
namespace rc\app\Models;

class Person extends Model 
{
    public $firstName;
    public $lastName;
    public function getFullName()
    {
         return $this->firstName + “, ” + $this->lastName;
    }
}
````

### Using libraries

Models, like controllers can load libraries. To load librarie with model, simply use `loadLibrary(“libraryName”);` method. **An instance of loaded library will appear as a property in your model with the library's name.**

> See the list of our native libraries [here](#).


Example: 

````php
namespace rc\app\Models;

class Person extends Model 
{
    public $firstName;
    public $lastName;

    public function __construct()
    {
        $this->loadLibrary(“Medoo”);
    }
    
    public function usingLibrary()
    {
        $this->Medoo->someMethod();
    }
}
````