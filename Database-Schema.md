![asdf](https://i.imgur.com/rtbgzDZ.png)

## Users

| Column        | Data Type | Details       |
|---------------|-----------|---------------|
| id            | integer   | pk, not null  |
| username      | varchar   | not null      |
| hashed_password | varchar | not null      |
| email         | varchar   | not null, unique|


## Posts

| Column        | Data Type     | Details              |
|---------------|-----------|--------------------------|
| id            | integer   | pk, not null             |
| title         | varchar   | not null                 |
| body          | text      | not null                 |
| user_id       | integer   | not null                 |
| created_at    | timestamp |                          |
| updated_at    | timestamp |                          |

* `user_id `references `users` table

## Comments

| Column        | Data Type | Details       |
|---------------|-----------|---------------|
| id            | integer   | pk, not null  |
| user_id       | integer   | not null      |
| post_id       | integer   | not null      |
| body          | varchar   | not null      |
| created_at    | timestamp |               |
| updated_at    | timestamp |               |

* `user_id` references `users` table
* `post_id` references `posts` table

## Likes

| Column        | Type      | Details       |
|---------------|-----------|---------------|
| id            | integer   | pk, not null  |
| like_counter  | integer   | not null      |
| user_id       | integer   | not null      |
| post_id       | integer   | not null      |

* `user_id` references `users` table
* `post_id` references `posts` table

