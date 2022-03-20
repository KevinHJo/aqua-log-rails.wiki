# HTML
+ `GET /` `StaticPagesController#root`

# API Endpoints

### `users`
+ `GET /api/users` - returns the user information`
+ `POST /api/users` - create new user
+ `DELETE /api/users/:id` - delete user

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `tanks`
+ `GET /api/tanks` - returns all tank information
+ `GET /api/tanks/:id` - returns specific tank
+ `POST /api/tanks` - create a tank
+ `PATCH /api/tanks/:id` - edit a tank
+ `DELETE /api/tanks/:id` - remove a tank

### `logs`
+ `GET /api/channels` - returns all logs
+ `GET /api/channels/:id` returns specific log
+ `POST /api/channels` - create a log
+ `PATCH /api/channels/:id` - edit a log
+ `DELETE /api/channels/:id` - remove a log

### `post`
+ `GET /api/posts` - returns relevant posts (filtered by `data`/`params`)
+ `GET /api/posts/:id` - returns post
+ `POST /api/posts` - creates a post
+ `PATCH /api/posts/:id` - edit a post
+ `DELETE /api/posts/:id` - remove a post
