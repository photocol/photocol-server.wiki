[TODO: DB type? unspecified as yet; most likely postgresql or mysql?]

### Overview of relationships:
User (image owner) to image: one-to-many
Collection to image: many-to-many (use junction table)
User (has access to image) to image (ACL): many to many (use junction table)

[Reference for one-to-one, one-to-many, and many-to-many relationships][1]

### User DB
- `uid` primary key, int
- `username` varchar
- `password` varchar
- [TODO: other data???]

### Collection DB
- ``

### Image DB
- `pid` primary key, int
- `uri` varchar
- `upload_date` date
- `uid` int (owner)

[1]: https://stackoverflow.com/a/7296873/2397327