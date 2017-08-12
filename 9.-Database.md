## Database

To communicate with database, we’re using [Medoo](https://medoo.in) framework. To load **Medoo** in your model or controller, simply type `$this->loadLibrary(“Medoo”);` and you’re ready to go. 

>To access an instance of Medoo object, use `$this->Medoo`.

Example:
  
````php
namespace rc\app\Models

class Person extends Model 
{
    public function __construct()
    {
        $this->loadLibrary(“Medoo”);
    }
    public function usingMedoo()
    {
        $this->Medoo->someMethod();
    }
}
````


### Basic database settings 
Setup your database parameters:

`rc/system/config/database.php` 

````php
$dbConfig = [
	// required
	'database_type' => 'mysql',
	'database_name' => 'yourDbname',
	'server' => 'yourDbHost',
	'username' => 'yourDbUsername',
	'password' => 'yourDbPassword',
];
````

> Please, visit [Medoo's](https://medoo.in) documentation to se available **config** options.

## Database examples

Tables:
````mysql
CREATE TABLE city (id INT(2) PRIMARY KEY AUTO_INCREMENT, name VARCHAR(20) NOT NULL);

CREATE TABLE person (id INT(2) PRIMARY KEY AUTO_INCREMENT, first_name VARCHAR(20) NOT NULL,
last_name VARCHAR(20) NOT NULL, email VARCHAR(30) NOT NULL, city_id INT(3) NOT NULL,
FOREIGN KEY (city_id)#  REFERENCES city(id));

/*
    city(id, name)
    person(id, first_name, last_name, email, city_id)
*/
````

### Inserting data
Syntax: `insert($table, $data)`
````php
$this->Medoo->insert("person", [
          'first_name' => 'Alfred',
          'last_name' => 'Borer',
          'email' => 'alfred35@gmail.com',
          'city_id' => 5
        ]);
````
> To get inserted row's **ID**, just type `$this->Medoo->id()` after inserting 

### Selecting data
Single table select: 

Syntax: `select($table, $columns, $where)`

Example without condition:

````php
    $data = $this->Medoo->select("person", [
        'first_name',
        'last_name',
        'email'
        ]);
````

Example with condition:

````php
    $data = $this->Medoo->select("person", [
        'first_name',
        'last_name',
        'email'
    ],[
        'city_id[>]' => 3
    ]);
````

Example with JOIN:

Syntax: `select($table, $join, $columns, $where)`

````php
// [>] == LEFT JOIN
// [<] == RIGH JOIN
// [<>] == FULL JOIN
// [><] == INNER JOIN

$data = $this->Medoo->select("person", [
    '[><]city' => ['city_id' => 'id']
],[
   'person.first_name',
   'person.last_name',
   'person.email',
   'city.name(city_name)'
],[
   'city.id[>]' => 1,
   'ORDER' => ['person.id' => "DESC"],
   'LIMIT' => 10
]);
````
Generated query:

````mysql
SELECT person.first_name, person.last_name, person.email, city.name as city_name
FROM person INNER JOIN city ON person.city_id = city.id 
WHERE city.id > 1 
ORDER BY person.id DESC
LIMIT 10;
````

### Updating data

Syntax: `update($table, $data, $where)`

Example:

````php
$data = $this->Medoo->update('person',[
    'first_name' => $faker->firstName,
    'email' => $faker->email
], [
    'id[=]' => 1
]);
````
> To see the number of rows affected by the last SQL statement: $data->rowCount();

### Deleting data

Syntax: `delete($table, $where)`

Example: 

````php
$data = $this->Medoo->delete('person',[
    'id[=]' => 1
]);
````
> To see the number of rows affected by the last SQL statement: $data->rowCount();


### Writing custom query

Syntax: `query($query)`

Without prepared statement:

````php
$data = $this->Medoo->query("SELECT * FROM person")->fetchAll();
````

Using prepared statement:
````php
$data = $this->Medoo->query(
    "SELECT * FROM person WHERE first_name = :first_name AND id=:id",[
        ":first_name" => "Rocio",
        ":id" => 2
    ]
)->fetchAll();
````
### These are just basic examples, Medoo has much more to offer! To find out everything you can do with Medoo, please visit their amazing [documentation](https://medoo.in/doc).