# Project Structure
The project looks like this:
```
.
├── .circleci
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

Each directory serves a unique purpose. They follow the general MVC convention. The `test` directory is bifurcated into `api` and `unit`. The former holds all the tests which tests endpoints, as a result of which the server needs to be started (this is managed by the testing script only). The latter contains unit testing of functionalities which can be done offline. `views` contain all the ejs templates and `partials` contain the resuable parts of the templates.

# Test Driver Development and Continuous Integration

This project follows the TDD approach; that means test cases are written first and then functionality is coded so that you pass all the tests. Before pushing any code, make sure to run the tests locally once. We use CircleCI to test all your code again once you make a pull request!

CircleCI's configuration can be found in `config.yml` under `.circleci` directory.