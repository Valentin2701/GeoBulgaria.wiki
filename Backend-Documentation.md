## Description

The backend is written in Node js and uses Express js.
It is connected to a NoSQL MongoDB through mongoose ORM. 

## Architecture

It is constructed of a couple of modules, including:
* models - the schemas for the DB (See them [here](https://github.com/Valentin2701/GeoBulgaria/wiki/DB-Schemas))
* services - The business logic of the application. Uses the schemas in the model to get data from DB (See them [here](https://github.com/Valentin2701/GeoBulgaria/wiki/BE-services-documentation))
* controllers - Resolve the requests using the services and gives the response (You can see the API documentation [here](https://github.com/Valentin2701/GeoBulgaria/wiki/API-Documentation))
* middlewares - Used mainly for authentication and authorization

## Features

* Using JWT for authentication and authorization
* Bcrypt to hash the passwords of the users

## Environments

* Local environment: http://localhost:5000