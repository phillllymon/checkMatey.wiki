# Database Schema
## users
| column name       | data type | details                         |
| ----------------- | --------- | ------------------------------- |
| id                | integer   | auto assigned                   |
| username          | string    | not null, unique, indexed       |
| email             | string    | not null, unique, indexed       |
| rating            | integer   | not null                        |
| password_digest   | string    | not null                        |
| session_token     | string    | not null, unique, indexed       |
| created_at        | datetime  | not null                        |
| updated_at        | datetime  | not null                        |

## games
| column name       | data type | details                         |
| ----------------- | --------- | ------------------------------- |
| id                | integer   | auto assigned                   |
| player_white_id   | integer   | not null, foreign key, indexed  |
| player_black_id   | integer   | not null, foreign key, indexed  |

