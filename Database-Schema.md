## `users`

|   column name   |  data type| details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`        | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `:email, unique: true`
* index on `:session_token, unique: true`

## `movies`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `title`       | string    | not null              |
| `description` | string    | not null              |
| `user_id`     | integer   | foreign_key           |
| `awsConnect`  | string     |                      |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* `user_id` references `users`

## `genres`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key         |
| `name`        | string    | not null, indexed              |
| `movie_id`    | integer   | not null, foreign key, indexed |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `movie_id` references `movies`
* index on `:movie_id, unique: true`

