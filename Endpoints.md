Unless otherwise noted, the `Content-Type: application/json` header is set for all data (POST requests and and JSON responses). For malformed requests, an empty status `400` response will be returned; otherwise `200` will be returned, with additional information in the response.

### User-related endpoints
|URI|Method|Description|Request|Response|Notes|
|---|---|---|---|---|---|
|`/signup`|POST|Create a user in the database|<pre>Content-Type: application/json<br>{<br>  "username": [username],<br>  "passwordHash": [passwordHash]<br>}</pre>|<pre>Content-Type: application/json<br>{<br>  "status": [statusCode]<br>}</pre>|`statusCode`:|

#### POST `/login`
Create a login session.
Request:
```json:

#### GET `/logout`

#### GET `/userdetails`