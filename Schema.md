**`users`**


```
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
| friend_id       | integer   | unique                    |
```
**`routes`**

```
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| distance    | string    | not null                       |
| duration    | integer   | not null                       |
| elevation   | integer   | not null                       |
| name        | string    | not null, indexed, unique      |
| description | text      |                                |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
```

**`workouts`**

```
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| user_id      | integer   | not null, indexed, foreign key |
| distance     | string    | not null                       |
| duration     | integer   | not null                       |
| elevation    | integer   | not null                       |
| name         | string    | not null                       |
| workout_type | string    | not null, indexed, unique      |
| description  | text      |                                |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
```

**`comments`**

```
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| workout_id  | string    | not null                       |
| body        | text      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | string    | not null                       |
```