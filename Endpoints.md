Set the `Content-Type: application/json` header for all data (POST requests and and JSON responses).

### User-related endpoints
#### POST `/signup`
Create a user in the database.
Request:
```json
{
    "username": [username],
    "passwordHash": [passwordHash]
}
```
Response:
On invalid input: `400`
On valid input:
```json
200 {
    "status": [statusCode]
}
```
where `statusCode` is one of the following:

0. Success

[TODO: decide and add error codes here]

#### POST `/login`

#### GET `/logout`

#### GET `/userdetails`