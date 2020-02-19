Set the `Content-Type: application/json` header for all data (POST requests and and JSON responses).

### User-related endpoints
#### POST `/signup`
Request:
```json
200 {
    "username": "[username]",
    "passwordHash": "[passwordHash]"
}
```
Response:
On success:
```json
{""}
```
On invalid input: ```400 Response```

#### POST `/login`

#### GET `/logout`

#### GET `/userdetails`