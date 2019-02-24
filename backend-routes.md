# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users` - returns the user information of displayed posts and for the User Search feature

* `GET /api/users/new` - sign up page

* `POST /api/users` - sign up

### `session`

* `GET /api/session/new` - log in page

* `POST /api/session` - log in

* `DELETE /api/session` - log out

### `posts`

* `GET /api/posts` - returns relevant posts (filtered by data/params)

* `GET /api/posts/:id` - returns post

* `POST /api/posts` - creates a post

* `PATCH /api/posts/:id` - edit a post

* `DELETE /api/posts/:id` - remove a post

### `likes`

* `POST /api/chirps/:post_id/likes` - like a post

* DELETE /api/chirps/:post_id/likes` - unlike a post

### `