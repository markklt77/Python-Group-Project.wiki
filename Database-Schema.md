## `users`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| firstName      | string    |                           |
| lastName       | string    |                           |
| username       | string    | not null,                 |
| email          | string    | not null, unique          |
| hashedPassword | string    | not null                  |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |


## `songs`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| url         | string    | not null              |
| userId      | integer   | not null, foreign key |
| genre       | string    | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `userId` references `users` table


## `albums`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| title         | string    | not null              |
| userId        | integer   | not null, foreign key |
| createdAt     | datetime  | not null              |
| updatedAt     | datetime  | not null              |

* `userId` references `users` table


## `albumSongs`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| songId        | integer   | not null, foreign key |
| albumId       | integer   | not null, foreign key |
| addedAt       | datetime  | not null              |

* `songId` references `songs` table
* `albumId` references `albums` table


## `likes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null, foreign key          |
| songId        | integer   | not null, foreign key          |
| likedAt       | datetime  | not null                       |

* `userId` references `users` table
* `songId` references `songs` table


## `playlists`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string    | not null              |
| userId        | integer   | not null, foreign key |

* `userId` references `users` table


## `playlistSongs`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| playlistId    | integer   | not null, foreign key |
| songId        | integer   | not null, foreign key |
| addedAt       | datetime  | not null              |

* `playlistId` references `playlists` table
* `songId` references `songs` table
