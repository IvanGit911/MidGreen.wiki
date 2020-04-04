# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up
+ `GET /API/users/:id` - account profile 
+ `PATCH /API/users/:id` - change user profile 
+ `GET /api/users/id/journals` - show author's journals

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out


### `categories`
+ `GET /api/categories` - catogory index page

### `journals`
+ `GET /api/categories/id/journals` - show all the journals under category
+ `GET /api/journals/:id` - show the journal
+ `POST /api/journals` - publish a journal
+ `PATCH /api/journals/:id` - edit a journal (only author could edit)
+ `DELETE /api/journals/:id` - remove a journal (only author could edit)

### `follows`
+ `POST /api/users/:id/thumbs` - follow a author
+ `DELETE /api/users/:id/likes` - unfollow a author