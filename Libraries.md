## Libraries

Libraries can be loaded within both **models** and **controllers**. To load a **library**, simply type `$this→loadLibrary(‘LibraryName’);`  inside _controller’s_ or _model’s_ method. 

> To load a library for entire controller/model, load it in it’s `__construct()` method.

**Libraries available by framework:**
1. [Medoo](https://medoo.in/) (Database framework)
2. FileUpload
3. [Validator](https://github.com/vlucas/valitron) (Input validation)
4. [PHPMailer](https://github.com/PHPMailer/PHPMailer)

### Medoo
To work with database, we choose to use Medoo framework. Feel free to use your own classes, but if you decide to go with Medoo, please visit their awesome documentation [here](https://medoo.in/doc), or see our examples [here](https://github.com/lukelukic/roughlycodingmvc/wiki/Database).

### FileUpload 
As its name suggests, this library is dedicated to file upload.

Usage: 

Load it inside Controller/Model's function typing `$this->loadLibrary('FileUpload');`

Properties:
````php
public $fileTypes; //Expects array: array('.jpg, '.png', '.gif');
public $uploadDirectory; //Your upload directory
public $maxSize; //Max file size in Bytes
````

Methods:
````php
public function upload($fileNameAttribute); //Name attribute of your <input type='file'/> tag; returns true or false based on upload's success
public function errors(); //Returns array of upload errors
````

Example: 
`rc/Controllers/upload.php`

````php
namespace rc\app\Controllers;

class Upload extends Controller
{
    public function upload()
    {
        if(post('upSubmit')) {
            $this->loadLibrary('FileUpload');
            $this->FileUpload->uploadDirectory = rootDir() . "uploads";
            $this->FileUpload->fileTypes = array('.jpg', '.jpeg','.gif', '.png');
            if($this->FileUpload->upload('picture')) {
              echo "UPLOADED!";
            } else {
              foreach($this->FileUpload->errors() as $err) {
                  echo $err . "</br>";
              }
            }
        }
    }
}
````

### PHPMailer
To send emails, we choose to use PHPMailer library. Feel free to build your own class or use php mail() function, but if you decide to use our choice, please visit their awesome github [page](https://github.com/PHPMailer/PHPMailer) for usage explanation. 

Modified example from their github page:

````php
public function mail()
{
    $this->loadLibrary("PHPMailer");

    //$this->PHPMailer->SMTPDebug = 3;                               // Enable verbose debug output

    $this->PHPMailer->isSMTP();                                      // Set mailer to use SMTP
    $this->PHPMailer->Host = 'smtp1.example.com;smtp2.example.com';  // Specify main and backup SMTP servers
    $this->PHPMailer->SMTPAuth = true;                               // Enable SMTP authentication
    $this->PHPMailer->Username = 'user@example.com';                 // SMTP username
    $this->PHPMailer->Password = 'secret';                           // SMTP password
    $this->PHPMailer->SMTPSecure = 'tls';                            // Enable TLS encryption, `ssl` also accepted
    $this->PHPMailer->Port = 587;                                    // TCP port to connect to

    $this->PHPMailer->setFrom('from@example.com', 'Mailer');
    $this->PHPMailer->addAddress('joe@example.net', 'Joe User');     // Add a recipient
    $this->PHPMailer->addAddress('ellen@example.com');               // Name is optional
    $this->PHPMailer->addReplyTo('info@example.com', 'Information');
    $this->PHPMailer->addCC('cc@example.com');
    $this->PHPMailer->addBCC('bcc@example.com');

    $this->PHPMailer->addAttachment('/var/tmp/file.tar.gz');         // Add attachments
    $this->PHPMailer->addAttachment('/tmp/image.jpg', 'new.jpg');    // Optional name
    $this->PHPMailer->isHTML(true);                                  // Set email format to HTML

    $this->PHPMailer->Subject = 'Here is the subject';
    $this->PHPMailer->Body    = 'This is the HTML message body <b>in bold!</b>';
    $this->PHPMailer->AltBody = 'This is the body in plain text for non-HTML mail clients';

    if (!$this->PHPMailer->send()) {
        echo 'Message could not be sent.';
        echo 'Mailer Error: ' . $this->PHPMailer->ErrorInfo;
    } else {
        echo 'Message has been sent';
    }
}
````

### Validator 
With [Valitron](https://github.com/vlucas/valitron) input validation becomes so easy. Check out their documentation to understand further usage.

**In order to make loading easier, we changed few things.**

**Loading Validator:**
````php
$this->loadLibrary('Validator');
````
**Preparing data to validate:**

````php
/*
    Validator expects data in an associative array form. 
    To provide data to validator do the fallowing:
*/
    $this->Validator->initialize($data);
````

> **Bro tip:** _you can use **superglobal** variables to initialize Validator with. This way, you can provide Validator with your entire form data_. Example:
````php
    $this->Validator->initialize($_POST);
````

**Setting validation rules and validating data:**
````php
/*
    To set validation rules, use rule() method 
    Here is a simple example, for more please visit Valitron's documentation
*/
   $array = array(
          'name' => 'Luke',
          'email' => 'luke@mail.com',
          'bool' => true,
        );

        $this->Validator->initialize($array);

        $this->Validator->rule('required', ['email','name']);
        $this->Validator->rule('email', 'email');
        $this->Validator->rule('boolean', 'bool');

        if($this->Validator->validate()) {
            echo "Valid!";
        } else {
            print_r($this->Validator->errors());
        }
````
