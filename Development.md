# Project Structure
The project looks like this:
```
munverse/
├── .circleci/
├── controllers/
├── middlewares/
├── models/
├── public/
├── routes/
├── test/
│   ├── api/
│   └── unit/
├── utils/
├── views/ 
|   └── partials/
├── config.js 
├── app.js
``` 

Each directory serves a unique purpose. They follow the general MVC convention. The `test` directory is bifurcated into `api` and `unit`. The former holds all the tests which tests endpoints, as a result of which the server needs to be started (this is managed by the testing script only). The latter contains unit testing of functionalities which can be done offline. `views` contain all the ejs templates and `partials` contain the resuable parts of the templates.

# Test Driver Development and Continuous Integration

This project follows the TDD approach; that means test cases are written first and then functionality is coded so that you pass all the tests. Before pushing any code, make sure to run the tests locally once. We use CircleCI to test all your code again once you make a pull request!

CircleCI's configuration can be found in `config.yml` under `.circleci` directory.

# File naming convention
All file names should be in small letters with snake_casing and should encapsulate the path details. For example, all files in the `routes` directories will be named as `*.routes.js`; like `auth.route.js`. Directories won't follow this convention and will be named normally. However, file names within subdirectories will follow a naming hierarchy.

For example,
```
src/
├── folder_one/
│   ├── file_one.folder_one.js
│   ├── folder_two/
│   |   ├── file_two.folder_two.folder_one.js

```