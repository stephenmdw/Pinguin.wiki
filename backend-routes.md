hello there

## HMTL
+ `GET /` - `StaticPagesController#FrontendIndex`

## `users`

+ `GET api/users/:id` - user show page
+ `POST /api/users` - create new user
+ `PATCH /api/users/:id` - edit user

## `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

## `boards`
+ `GET /api/boards/:id` - show board 
+ `POST /api/boards` - create board
+ `PATCH /api/boards/:id` - update board
+ `DELETE /api/boards/:id` - delete board

## `pins`
+ `GET /api/pins/:id` - show pin
+ `GET /api/pins` - pin index (discover page)
+ `POST /api/pins` - create pin
+ `PATCH /api/pins/:id` - update/edit pin
+ `DELETE /api/pins/:id` - delete pin

## `comments`
+ `POST /api/comments` - create comment
+ `PATCH /api/comments/:id` - update comment
+ `DELETE /api/comments/:id` - delete comment

## `follows`
+ `POST /api/users/:user_id/follows` - follow user
+ `DELETE /api/follow/:user_id` - unfollow user