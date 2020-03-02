## users

|   column name   |  data type| details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on :username, unique: true
* index on :session_token, unique: true

## movies

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, indexed, primary key |
| title       | string    | not null              |
| description | string    | not null              |
| user_id     | integer   |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on :id

## genres

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key, indexed |
| name        | string    | not null, indexed              |
| movie_id    | integer   | not null, foreign key, indexed |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on [:id, :movie_id], unique: true

## user_movies

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key, indexed |
| name        | string    | not null, indexed              |
| movie_id    | integer   | not null, foreign key, indexed |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on [:id, :movie_id], unique: true

