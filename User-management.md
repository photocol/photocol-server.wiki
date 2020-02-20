### User fields
- UID (primary-key, unique, auto-increment)
- Username (unique, VARCHAR(64))
- Password (password, VARCHAR(128))

### Sessions
User login sessions are managed with Spark.

### Security
[TODO: work out details here]

### Related [endpoints][1]
- `/signup`
- `/login`
- `/logout`
- `/username` (to show user details)

[1]: ./Endpoints