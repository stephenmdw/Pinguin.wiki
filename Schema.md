# Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ Index on `username, unique: true`
+ Index on `session_token, unique: true`
+ `has_many pins`
+ `has_many boards`
+ `has_many comments`
+ `has_many followers`
+ `has_many followings`

## `pins`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `board_id`    | integer   | foreign key                    |
| `title`       | string    | not null                       |
| `description` | string    |                                |
| `alt_text`    | string    |                                |
| `destination_link` | string    |                                |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ index on `user_id`
+ `belongs_to user`
+ `belongs_to board`

## `boards`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `description` | string    |                                |
| `secret`      | boolean   |                                |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ index on `user_id`
+ `has_many pins`
+ `belongs_to user`

## `comments`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `body`       | string    | not null                       |
| `author_id`  | integer   | not null, indexed, foreign key |
| `pin_id`     | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ index on `author_id` which references users
+ index on `pin_id` which references users
+ `belongs_to commenter`
+ `belongs_to pin`

## `follows`

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `follower_id`  | integer   | not null, indexed, foreign key |
| `following_id` | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

+ index on `follower_id`
+ index on `following_id`
+ `belongs_to user`
