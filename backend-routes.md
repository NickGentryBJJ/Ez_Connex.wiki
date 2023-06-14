# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `GET /api/users` - returns the users index
+ `GET /api/users/id` - returns a user based on userId 
+ `POST /api/users` - sign up

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `posts`
+ `GET /api/posts` - returns relevant posts (filtered by `data`/`params`)
+ `GET /api/posts/:id` - returns a post based on postId
+ `POST /api/posts` - creates a post
+ `PATCH /api/posts/:id` - edit a post
+ `DELETE /api/posts/:id` - remove a post

### `comments`
+ `POST /api/comments` - comment on a post
+ `DELETE /api/comments/:id` - delete a comment