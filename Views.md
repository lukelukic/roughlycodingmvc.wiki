## Views

The **view** represents the data that is being presented to the users. Basically, views are building blocks for your web pages. Usually, Your web page is going to be made out of several views. **Views** are being loaded by _**controller**_, using `loadView('viewName')` method. 

### Creating views

Your views are located in `rc/app/Views` folder. To create a view, you simply create an `.php` file containing some markup data with some style and you are ready to go. 

> **Bro tip:**
divide your pages into small blocks and call them dynamically in every controller’s function you want to have graphic representation. Doing it this way, you will avoid writing same blocks of code several times. Create one file for `<head></head>`, one for `<footer></footer>` and load them wherever needed. 