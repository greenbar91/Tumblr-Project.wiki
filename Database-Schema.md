### Users

| Column        | Data Type | Details       |
|---------------|-----------|---------------|
| id            | integer   | pk, not null  |
| username      | varchar   | not null      |
| hashed_password | varchar | not null      |
| email         | varchar   | not null, unique|


### Posts

| Column        | Data Type     | Details              |
|---------------|-----------|--------------------------|
| id            | integer   | primary key              |
| title         | varchar   | not null                 |
| body          | text      | not null                 |
| user_id       | integer   | not null                 |
| created_at    | timestamp |                          |
| updated_at    | timestamp |                          |

### Comments

| Column        | Data Type | Details       |
|---------------|-----------|---------------|
| id            | integer   | pk, not null  |
| user_id       | integer   | not null      |
| post_id       | integer   | not null      |
| body          | varchar   | not null      |
| created_at    | timestamp |               |
| updated_at    | timestamp |               |

### Likes

| Column        | Type      | Details       |
|---------------|-----------|---------------|
| id            | integer   |               |
| like_counter  | integer   |               |
| user_id       | integer   |               |
| post_id       | integer   |               |