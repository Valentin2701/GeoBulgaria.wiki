# Interface

## Authentication API

* POST /register - registers the user (guest)
* POST /login - login user (guest)
* POST / logout - logout user (user)

## Tests API

* GET /tests - fetches all the tests in the DB
* GET /tests/{testId} - fetches a single test
* GET /tests/{testId}/{questionId} - fetches data about a single question
* POST /tests/{testId} - submit a test
* POST /tests/{testId}/{questionId} - checks a single question