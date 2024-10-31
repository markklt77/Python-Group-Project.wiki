## `users`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| firstName      | string    |                           |
| lastName       | string    |                           |
| username       | string    | not null,                 |
| email          | string    | not null, unique          |
| hashedPassword | string    | not null                  |
| created_at     | datetime  | not null                  |
| updated-at     | datetime  | not null                  |


## `songs`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| url         | string    | not null              |
| userId      | integer   | not null, foreign key |
| genre       | string    | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `userId` references `users` table


## `albums`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| title         | string    | not null              |
| userId        | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `userId` references `users` table


## `albumSongs`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| song_id       | integer   | not null, foreign key |
| album_id      | integer   | not null, foreign key |
| addedAt       | datetime  | not null              |

* `song_id` references `songs` table
* `album_id` references `albums` table


## `likes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null, foreign key          |
| song_id       | integer   | not null, foreign key          |
| likedAt       | datetime  | not null                       |

* `userId` references `users` table
* `song_id` references `songs` table


## `playlists`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string    | not null              |
| user_id       | integer   | not null, foreign key |

* `user_id` references `users` table


## `playlistSongs`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| playlist_id   | integer   | not null, foreign key |
| song_id       | integer   | not null, foreign key |
| addedAt       | datetime  | not null              |

* `playlist_id` references `playlists` table
* `song_id` references `songs` table
