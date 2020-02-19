Set the `Content-Type: application/json` header for all data (POST requests and and JSON responses).

### User-related endpoints
#### POST `/signup`
Create a user in the database.
Request:
```json
{
    "username": "[username]",
    "passwordHash": "[passwordHash]"
}
```
Response:
On valid input:
```json
200 {
    "status": [statusCode]
}
```
On invalid input: `400`

#### POST `/login`

#### GET `/logout`

#### GET `/userdetails`