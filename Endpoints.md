Unless otherwise noted, the `Content-Type: application/json` header is set for all data (POST requests and and JSON responses). For malformed requests, an empty status `400` response will be returned; otherwise `200` will be returned, with additional information in the response.

### User-related endpoints
|URI|Method|Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Request|Response|Notes&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|
|:--|:--|:--|:--|:--|:--|
|`/signup`|POST|Create a user in the database and create a login session.|<pre>{<br>  "username": [username],<br>  "passwordHash": [passwordHash]<br>}</pre>|<pre>{<br>  "status": [statusCode]<br>}</pre>|`statusCode`:|
|`/login`|POST|Create a login session.|<pre>{<br>  "username": [username],<br>  "passwordHash": [passwordHash]<br>}</pre>|<pre>{<br>  "status": [statusCode]<br>}</pre>|`statusCode`:|
|`/logout`|GET|Destroy a login session.|No data.|<pre>{<br>  "status": [statusCode]<br>}</pre>|`statusCode`:|
|`/userdetails`|GET|Get details about the current login session.|No data.|<pre>{<br>  "status": [statusCode]<br>}</pre>|`statusCode`:|