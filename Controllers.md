## Controllers

Controller is an communication medium for views and models. It calls both models and views, can load libraries, process HTTP requests and generate whole web pages with those assets. 

### Creating controllers 

Your controllers are located in `rc/app/Controllers` folder. To create a controller, You must extend **Controller** class. Besides that, You must provide an **index()** method, since it is a default method called when no method is provided in URL. 