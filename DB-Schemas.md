[TODO: DB type? unspecified as yet; most likely postgresql or mysql?]

### Overview of relationships:
- User access to image (ACL): many-to-many
- User access to collection (ACL): many-to-many
- Collection to image: many-to-many

Junction tables are required for all of these.

[Reference for one-to-one, one-to-many, and many-to-many relationships][1]

### User DB
- `uid` primary key, int
- `username` varchar
- `password` varchar
- [TODO: other data???]

### Collection DB
- `uid`

### Image DB
- `pid` primary key, int
- `uri` varchar
- `upload_date` date
- `uid` int (owner)

[1]: https://stackoverflow.com/a/7296873/2397327