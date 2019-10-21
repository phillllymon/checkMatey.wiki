# Database Schema
## `users`
| column name       | data type | details                         |
| ----------------- | --------- | ------------------------------- |
| `id`              | integer   | primary key, auto assigned      |
| `username`        | string    | not null, unique, indexed       |
| `email`           | string    | not null, unique, indexed       |
| `rating`          | integer   | not null                        |
| `password_digest` | string    | not null                        |
| `session_token`   | string    | not null, unique, indexed       |
| `created_at`      | datetime  | not null                        |
| `updated_at`      | datetime  | not null                        |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `games`
| column name       | data type | details                         |
| ----------------- | --------- | ------------------------------- |
| `id`              | integer   | primary key, auto assigned      |
| `player_white_id` | integer   | not null, foreign key, indexed  |
| `player_black_id` | integer   | not null, foreign key, indexed  |
| `moves`           | text      | not null                        |
| `winner`          | integer   | not null                        |
| `ending`          | string    | not null                        |
| `created_at`      | datetime  | not null                        |
| `updated_at`      | datetime  | not null                        |
* `player_white_id` references `users`
* `player_black_id` references `users`
* index on `player_white_id`
* index on `player_black_id`

## `posts`
| column name       | data type | details                         |
| ----------------- | --------- | ------------------------------- |
| `id`              | integer   | primary key, auto assigned      |
| `author_id`       | integer   | not null, foreign key, indexed  |
| `post_type`       | string    | not null                        |
| `content`         | text      | not null                        |
| `game_id`         | integer   | foreign key                     |
| `start_move`      | integer   |                                 |
| `end_move`        | integer   |                                 |
* `author_id` references `users`
* `game_id` references `games`
* index on `author_id`




