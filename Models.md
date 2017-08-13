## Models

The Model represents data structure. It basically provides data for your application and can be designed in two ways: 
1. To work with database
2. To provide data outside of database’s scope

### Database Model

To create a model that works with database, Your newly created model must extend '**DbModel**'. After extending **DbModel** you are bound to override 4 methods : 
````php
public function insertIntoDb($dbInstance)
public function deleteFromDb($dbInstance)
public function updateInDb($dbInstance)
public function selectOne($dbInstance)
````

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

Fully qualified **database model** implementation with **Medoo**: 

````php
namespace rc\app\Models;

class Person extends DbModel
{
    public $id;
    public $firstName;
    public $lastName;
    public $email;

    public function insertIntoDb($db)
    {
        $db->insert('person', [
            'first_name' => $this->firstName,
            'last_name' => $this->lastName,
            'email' => $this->email,
            'city_id' => 2
        ]);
        return $db->id() ? $db->id() : $db->error();
    }

    public function deleteFromDb($db)
    {
        $result =  $db->delete('person', [
            'id[=]' => $this->id
        ]);
        return $result->rowCount();
    }

    public function updateInDb($db)
    {
        $result = $db->update('person', [
            'first_name' => $this->firstName,
            'last_name' => $this->lastName,
            'email' => $this->email
        ], [
            'id[=]' => $this->id
        ]);
        return $result->rowCount();
    }

    public function selectOne($db)
    {
        $data = $db->select('person', [
          'first_name',
          'last_name',
          'email',
          'id'
        ],[
          'id[=]' => $this->id
        ]);

        if($data) {
            $person = new $this;
            $person->firstName = $data[0]['first_name'];
            $person->last_name = $data[0]['last_name'];
            $person->email = $data[0]['email'];
            $person->id = $data[0]['id'];
            return $person;
        } else {
            return false;
        }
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