# Postgres Database Schema
## `users`
| column name       | data type | details                   | misc.                    |
|-------------------|-----------|---------------------------|--------------------------|
| `id`              | integer   | not null, primary key     |                          |
| `email`           | string    | not null, indexed, unique |                          |
| `password_digest` | string    | not null                  |                          |
| `session_token`   | string    | not null, indexed, unique |                          |
| `created_at`      | datetime  | not null                  |                          |
| `updated_at`      | datetime  | not null                  |                          | 
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique true`

## `boards`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `board_name` | string    | not null                       |
| `author_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `member_id` references `users`
* index on `member_id`

## `lists`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `title`      | string    | not null                       |
| `board_id`   | integer   | not null, indexed, foreign key |
| `creator_id` | integer.  | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `board_id` references `boards`
* `creator_id` references `users`
* index on `board_id`
* index on `creator_id`

## `cards`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null                       |
| `description` | text      | not null                       |
| `due_date`    | date      | not null                       |
| `list_id`     | integer   | not null, indexed, foreign key |
| `creator_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `list_id` references `lists`
* `creator_id` references `users`
* index on `list_id`
* index on `creator_id`

## `comments`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `body`       | text      | not null                       |
| `card_id`    | integer   | not null, indexed, foreign key |
| `creator_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on `card_id`
* index on `author_id`
* `card_id` references cards
* `creator_id` references users
