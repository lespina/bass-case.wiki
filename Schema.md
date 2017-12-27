## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| profile_img_url | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| location        | string    | not null                  |
| banner_img_url  | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## `songs`

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| profile_img_url | string    | not null              |
| title           | string    | not null              |
| artist_id       | integer   | not null, indexed     |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

## `comments`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| body        | string    | not null              |
| song_id     | integer   | not null              |
| user_id     | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |