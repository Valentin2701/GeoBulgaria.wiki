# Services

## Authentication services

* register - creates the User in the DB and a jwt token. Returns both.
* login - finds user in DB (if exists), compares hashed passwords, creates a jwt token and returns the user and the token.