## HTML ##
* `GET /` `StaticPagesController#root` - renders html with root element

## API Endpoints ##

### **`users`**
* `GET /api/users` - returns all users
* `GET /api/users/:id` - returns one user
* `POST /api/users` - creates a new user
* `DELETE /api/users/:id` - deletes the user account

### **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### **`posts`**
* `GET /api/posts` - returns all posts
* `GET /api/users/:id/posts` - returns all posts from the specified user
* `GET /api/posts/:id` - returns one post
* `POST /api/posts` - creates a new post
* `PATCH /api/posts/:id` - updates the specified post
* `DELETE /api/posts/:id` - deletes the specified post

### **`games`**
* `GET /api/users/:id/games` - returns all games for the user with the specified :id
* `GET /api/games/:id` - return the specified game
* `POST /api/games` - creates a new game

 