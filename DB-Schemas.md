# Schemas

## User

* username: string, required
* email: string, required, unique
* password: string, required, hashed before saving to DB