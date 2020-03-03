[TODO: DB type? unspecified as yet; most likely postgresql or mysql?]

### Overview of relationships:
- User ownership of image: one to many
- User access to collection (ACL): many-to-many (w/ junction table)
- Collection to image: many-to-many (w/ junction table)

Junction tables are required for all of these.

- [Reference for one-to-one, one-to-many, and many-to-many relationships][1]
- [Access control design][2]

### User table
- `uid` primary key, int, auto_increment
- `email` varchar, unique
- `username` varchar
- `password` varchar

### Collection table
- `cid` primary key, int, auto_increment
- `name` varchar
- `uri` varchar
- `pub` boolean

### Image table
- `pid` primary key, int
- `uri` varchar
- `upload_date` date
- `description` varchar
- `uid` int (owner)
- `orig_uid` int (original uploader; if duplicated)

### Collection ACL junction table
- `cid` int
- `uid` int
- `role` int

### Image-collection junction table
- `pid` int
- `cid` int

[1]: https://stackoverflow.com/a/7296873/2397327
[2]: ./Access-control-design