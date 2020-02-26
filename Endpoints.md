Unless otherwise noted, the `Content-Type: application/json` header is set for all data (POST requests and and JSON responses). For malformed requests, an HTTP `400 Bad Request` response will be returned; otherwise HTTP status `200 OK` will be returned, with one of the following status codes and an optional payload.

### Status codes
|Status|Meaning|Endpoints
|:--|:--|:--|
|0|Success.|all|
|1|Misc.; returns error message as payload.|for debugging and external errors|
|100|Non-unique credentials.|`/signup`|
|101|Invalid username.|`/signup`|
|102|Username not found.|`/login`|
|103|Invalid credentials.|`/login`|
|104|Not logged in.|`/logout`<br>`/userdetails`|
|200|Invalid collection name.|`/collection/new`<br>`/collection/:collectionName/edit`|
|201|Non-unique collection name.|`/collection/new`|
|202|Insufficient collection permissions.|`/collection/:collectionName/delete`<br>`/collection/:collectionName/edit`<br>`/collection/:collectionName/changeacl`<br>`/collection/:collectionName/uploadImage`<br>`/collection/:collectionName/uploadaddimage`|
|203|Description formatting or length.|`/collection/new`<br>`/collection/:collectionName/edit`|

### User-related endpoints
|URI|Method|Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Request|Response Payload|Notes&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|
|:--|:--|:--|:--|:--|:--|
|`/signup`|POST|Create a user in the database and create a login session.|<pre>{<br>  "username": [username],<br>  "passwordHash": [passwordHash]<br>}</pre>|No payload.|None.|
|`/login`|POST|Create a login session.|<pre>{<br>  "username": [username],<br>  "passwordHash": [passwordHash]<br>}</pre>|No payload.|None.|
|`/logout`|GET|Destroy a login session.|No data.|No payload.|None.|
|`/userdetails`|GET|Get details about the current login session.|No data.|<pre>{<br>  "user": [User]<br>}</pre>|The `User` object consists of username.|

### Collection-related endpoints
All of these endpoints require the user to be signed in. Otherwise, an HTTP `403 Forbidden` will be returned to the client.

|URI|Method|Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Request|Response Payload|Notes&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|
|:--|:--|:--|:--|:--|:--|
|`/collection/new`|POST|Create a new collection.|<pre>{<br>  "name": [collectionName]<br>  "desc": [description]<br>  "public": [isPublic?]<br>}</pre>|No payload.|None.|
|`/collection/:collectionName/delete`|POST|Delete a collection.|No data.|No payload.|None.|
|`/collection/:collectionName/edit`|POST|Update various attributes of a collection.|Specifying any of the following parameters will allow updating those attributes of the collection.<pre>{<br>  "name": [newCollectionName]<br>  "desc": [newDescription]<br>  "public": [isPublic?]<br>}</pre>|No payload.|None.|
|`/collection/:collectionName/changeacl`|POST|Add/remove edit a user's ACL role for a collection, as described in [Access control design][1].|<pre>{<br>  "aclRecords": [<br>    {<br>      "username": [username],<br>      "role": [adjustedRole]<br>    },<br>    // \...<br>  ]<br>}</pre>|No payload.|None.|
|`/collection/:collectionName/addimage`|POST|Add an image already uploaded to the user's account.|<pre>{<br>  "imageUri": [imageURI]<br>}</pre>|No payload.|None.|
|`/collection/:collectionName/uploadaddimage`|PUT|Upload an image and add it to this collection and the user's account. (See more details under `/uploadimage` endpoint.)|<pre>{<br>  "name": [imageName],<br>  "desc": [imageDescription]<br>}</pre>|No payload.|None.|

TODO: endpoint for reordering collections and adding collaborators. First have to create a structure to allow and store ordering of a collection.

[1]: ./Access-control-design