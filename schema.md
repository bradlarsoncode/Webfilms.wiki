### users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on ```session_token, unique: true```

### films

| column name | data type | details                         |
|-------------|-----------|---------------------------------|
| id          | integer   | not null, primary key           |
| title       | string    | not null                        |
| year        | integer   | not null                        |
| rating      | string    | not null                        |
| description | text      | not null                        |
| genre_id    | integer   | not null, foreign key, indexed  |
| created_at  | datetime  | not null                        |
| updated_at  | datetime  | not null                        |

* index on ```title```
* index on ```genre_id```
* index on ```session_token, unique: true```
* ```genre_id``` references ```genres```

### queues

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

*```user_id``` references ```users```

### genres

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* index on ```name```

### thumbs(bonus)

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| movie_id    | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on ```user_id```
* index on ```movie_id```