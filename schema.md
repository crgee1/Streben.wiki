# Database Schema

## **`users`**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `session_token, unique: true`


* has_many `routes`
* has_many `workouts`
* has_many `friendships`
* has_many `friends` through `friendships`

## **`routes`**

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `distance`    | float    | not null                       |
| `duration`    | integer      | not null                       |
| `elevation`   | integer   | not null                       |
| `name`        | string    | not null, indexed, unique      |
| `description` | text      |                                |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `name, unique: true`


* belongs_to `user`
* has_many `locations`

## **`locations`**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `route_id`       | integer   | not null, indexed, foreign key     |
| `order`        | integer    | not null |
| `latitude` | float    | not null                  |
| `longitude`   | float    | not null |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* belongs_to `route`

## **`workouts`**

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `user_id`      | integer   | not null, indexed, foreign key |
| `distance`     | float     | not null                       |
| `duration`     | integer     | not null                       |
| `elevation`    | integer   | not null                       |
| `name`         | string    | not null                       |
| `workout_type` | string    | not null, indexed, unique      |
| `description`  | text      |                                |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* belongs_to `user`

## **`comments`**

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `workout_id`  | string    | not null, indexed, foreign key |
| `body`        | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `user_id` references `users`
* `workout_id` references `workouts`
* index on `[:workout_id, :user_id], unique: true`

## **`friendships`**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, foreign key  |
|`friend_id`   | integer   | not null, foreign key          |

* index on `[:user_id, :friend_id], unique: true`
* `user_id` references `users`
* friend_id references users
* belongs_to `user`
* belongs_to `friend` 