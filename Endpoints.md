Unless otherwise noted, the `Content-Type: application/json` header is set for all data (POST requests and and JSON responses). For malformed requests, an HTTP `400 Bad Request` response will be returned; otherwise HTTP status `200 OK` will be returned, with one of the following status codes and an optional payload.

### HTTP Status codes
|Status|Meaning|
|:--|:--|
|200 OK|Success.|
|304 Not Modified|For caching (image resources).|
|400 Bad Request|Invalid request parameters, wrong `Content-Type` header, or malformed input.|
|403 Forbidden|Not accessible to the public; must be signed in.|
|404 Not Found|Entity not found or not accessible to the current viewer.|
|418 I'm a Teapot|I'm a teapot.|
|500 Internal Server Error|Server blew up.|

### JSON Status codes
These are for successful requests (HTTP `200: OK`).

|Status|Code|Meaning|Endpoints
|:--|:--|:--|:--|
|0|`STATUS_OK`|Success.|all|
|1|`STATUS_MISC`|Misc.; returns error message as payload.|Used for context-specific, internal contexts to signal not STATUS_OK.|
|100|`STATUS_CREDENTIALS_NOT_UNIQUE`|Non-unique credentials.|`/signup`|
|101|`STATUS_USER_FOUND`|User exists.|`/signup`|
|102|`STATUS_USER_NOT_FOUND`|User not found.|`/login`|
|103|`STATUS_USER_INVALID`|User invalid.|`/login`|
|104|`STATUS_CREDENTIALS_INVALID`|Invalid credentials.|`/login`|
|105|`STATUS_NOT_LOGGED_IN`|Not logged in.|`/logout`<br>`/userdetails`|
|106|`STATUS_LOGGED_IN`|Already logged in.|`/signup`<br>`/login`|
|200|`STATUS_COLLECTION_NAME_INVALID`|Invalid collection name.|`/collection/new`<br>`/collection/:collectionName/edit`|
|201|`STATUS_COLLECTION_NAME_NOT_UNIQUE`|Non-unique collection name.|`/collection/new`|
|202|`STATUS_INSUFFICIENT_COLLECTION_PERMISSIONS`|Insufficient collection permissions.|`/collection/:collectionName/delete`<br>`/collection/:collectionName/edit`<br>`/collection/:collectionName/changeacl`<br>`/collection/:collectionName/uploadimage`|
|203|`STATUS_INVALID_COLLECTION_DESCRIPTION`|Invalid description formatting or length.|`/collection/new`<br>`/collection/:collectionName/edit`|
|303|`STATUS_IMAGE_MIMETYPE_INVALID`|Invalid image mimetype.|`/image/upload`|
|304|`STATUS_IMAGE_NAME_INVALID`|Invalid image name formatting or length.|`/image/:imageuri/update`|
|305|`STATUS_IMAGE_DESCRIPTION_INVALID`|Invalid image description formatting or length.|`/image/:imageuri/update`|
|306|`STATUS_IMAGE_NOT_FOUND`|Image not found.|None -- internal use only.|

### User-related endpoints
|URI|Method|Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Request|Response Payload|Notes&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|
|:--|:--|:--|:--|:--|:--|
|`/signup`|POST|Create a user in the database and create a login session.|<pre>{<br>  "username": [username],<br>  "passwordHash": [passwordHash]<br>}</pre>|No payload.|None.|
|`/login`|POST|Create a login session.|<pre>{<br>  "username": [username],<br>  "passwordHash": [passwordHash]<br>}</pre>|No payload.|None.|
|`/logout`|GET|Destroy a login session.|No data.|No payload.|None.|
|`/userdetails`|GET|Get details about the current login session.|No data.|<pre>{<br>  "user": [User]<br>}</pre>|The `User` object consists of username.|

### Collection-related endpoints
|URI|Method|Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Request|Response Payload|Notes&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|
|:--|:--|:--|:--|:--|:--|
|`/usercollections`|GET|Get the list of all collections the user has access to.|No data.|<pre>[<br>  {<br>    "uri": [uri],<br>    "name": [name],<br>    "aclList": [{<br>      "email": "current user",<br>      "role": [userRole]<br>      }]<br>  }<br>]</pre>|None.|
|`/collection/new`|POST|Create a new collection.|<pre>{<br>  "name": [collectionName]<br>  "desc": [description]<br>  "public": [isPublic?]<br>}</pre>|No payload.|None.|
|`/collection/:username/:collectionuri/delete`|POST|Delete a collection.|No data.|No payload.|None.|
|`/collection/:username/:collectionuri/edit`|POST|Update various attributes of a collection.|Specifying any of the following parameters will allow updating those attributes of the collection.<pre>{<br>  "name": [newCollectionName]<br>  "desc": [newDescription]<br>  "public": [isPublic?]<br>}</pre>|No payload.|None.|
|`/collection/:collectionuri/changeacl`|POST|Add/remove edit a user's ACL role for a collection, as described in [Access control design][1].|<pre>{<br>  "aclRecords": [<br>    {<br>      "username": [username],<br>      "role": [adjustedRole]<br>    },<br>    // \...<br>  ]<br>}</pre>|No payload.|None.|
|`/collection/:collectionuri/addimage`|POST|Add an image already uploaded to the user's account.|<pre>{<br>  "imageUri": [imageURI]<br>}</pre>|No payload.|None.|
|`/collection/:username/:collectionuri/photos`|GET|Get the list of all photos in the given collection, assuming the current user has access permissions to the given collection.|No data.|<pre>[<br>  {<br>    "uri": [uri],<br>    "description": [description],<br>    "upload_date": [upload_date]<br>  }<br>]</pre>|None.|

TODO: endpoint for reordering collections and adding collaborators. First have to create a structure to allow and store ordering of a collection.

### Image-related endpoints

|URI|Method|Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Request|Response Payload|Notes&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|
|:--|:--|:--|:--|:--|:--|
|`/userphotos`|GET|Get the list of all photos owned by the current user.|No data.|<pre>[<br>  {<br>    "uri": [uri],<br>    "description": [description],<br>    "upload_date": [upload_date]<br>  }<br>]</pre>|None.|
|`/image/:imageuri`|GET|The endpoint to control image access (i.e., this is the permalink for uploaded images). This will only show for a viewer if they have view access to at least one collection containing this image, and caching prevents other users from viewing private images.|No data.|`Response-type: [mimetype]`<br>(Raw image data.)|Not a JSON response.|
|`/image/upload`|PUT|Upload an image. This will be saved to the current user, and should be followed with a request to change the attributes of the image. A default (unique) name and empty description will be provided for this image, in the case that this upload fails but the subsequent attribute change doesn't occur. Image URI is randomly generated, and returned.|`Content-Type: [mimetype]`<br>(Raw image data.)|<pre>{<br>  "imageUri": [imageURI]<br>}</pre>|Not a JSON request. Idempotent; also used to replace an image.|
|`/image/:imageuri/update`|POST|Edit an image's parameters.|<pre>{<br>  "name": [imageName],<br>  "desc": [imageDescription]<br>}</pre>|No payload.|None.|
|`/image/:imageuri/duplicate`|POST|Creates a copy of the image (with a separate URI and detached attributes) to the current user.|No data.|<pre>{<br>  "imageUri": [imageURI]<br>}</pre>|

[1]: ./Access-control-design