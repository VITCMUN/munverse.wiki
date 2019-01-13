# Project Structure
The project looks like this:
```
.
├── controllers
├── middlewares
├── models
├── public
├── routes
├── test
│   ├── api
│   └── unit
├── utils 
├── views 
|   └── partials 
├── config.js 
├── app.js
``` 

Each directory serves a unique purpose. They follow the general MVC convention. The test directory is bifurcated into api and unit. The former holds all the tests which tests endpoints, as a result of which the server needs to be started (this is managed by the testing script only). The latter contains unit testing of functionalities which can be done offline. Views contain all the ejs templates and partials contain the resuable parts of the templates.