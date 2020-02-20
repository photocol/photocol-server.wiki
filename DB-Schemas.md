[TODO: DB type? unspecified as yet; most likely postgresql or mysql?]

[TODO: need to think through some of the ACLs for images/collections]

### Overview of relationships:
- User access to image (access control list, ACL): many-to-many
- User access to collection (ACL): many-to-many
- Collection to image: many-to-many

Junction tables are required for all of these.

[Reference for one-to-one, one-to-many, and many-to-many relationships][1]

### User table
- `uid` primary key, int
- `username` varchar
- `password` varchar
- [TODO: other data???]

### Collection table
- `cid` primary key, int

### Image table
- `pid` primary key, int
- `uri` varchar
- `upload_date` date

### Collection ACL table
- `cid` int
- `uid` int
- `role` int

### Image ACL table
- `pid` int
- `uid` int
- `role` int

### Image-collection table
- `pid` int
- `cid` int

[1]: https://stackoverflow.com/a/7296873/2397327