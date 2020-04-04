# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up
+ `GET /api/users/:user_id` - account profile 
+ `PATCH /api/users/:user_id` - change user profile 

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out


### `categories`
+ `GET /api/categories/:category_id` - category show page with journals

### `journals`
+ `GET /api/journals/:journal_id` - show the journal
+ `POST /api/journals` - publish a journal
+ `PATCH /api/journals/:id` - edit a journal (only author could edit)
+ `DELETE /api/journals/:id` - remove a journal (only author could delete)

### `follows`
+ `POST /api/users/:user_id/follows` - follow a author
+ `DELETE /api/users/:user_id/follows` - unfollow a author