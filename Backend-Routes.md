# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Songs

* A user may view all songs.

  * `GET /api/songs/`

```js
{ 
  songs: [
    {
      id: 1,
      title: "Rock",
      artist: "",
      album: "",
      length: "3:32"
    },
  ]
}
```

* or get individual songs

  * `GET /api/songs/:songId`

```js
{
    id: 2,
    title: "Roll",
    artist: "",
    album: "",
    year: '',
    genre: '',
    likes: '',
    length: "2:59",
},
```

* A user may upload songs

  * `POST /api/songs`

```js
{
    title: "New",
    artist: "",
    year: '',
    genre: '',
    likes: 0,
    length: "4:06",
},
```

* A user may update and delete their uploaded songs
  
  * `PUT /api/songs/:songId`

```js
{
    title: "Smooth",
    artist: "Someone",
    album: "Something",
    year: 2024,
    genre: "Jazz",
    likes: 0,
    length: "6:56",
},
```

  * `DELETE /api/songs/:songId`

```js
  { message: "Successfully deleted" }
```

## Albums

* A user may view all albums and get individual albums.

  * `GET /api/albums/`

```js
{ albums: [
    {
      id: 2,
      title: "Album",
      artist: "",
      year: '',
    },
  ]
}
```

  * `GET /api/albums/:albumId`

```js
{
    id: 2,
    title: "Album",
    artist: "",
    year: '',
    songs: []
},
```

* A user may add songs to an album they created

  * `POST /api/albums/:albumId/songs`

```js
{
      id: 1,
      title: "Rock",
      artist: "",
      length: "3:32"
    },
```

* A user may update and delete their uploaded albums
  
  * `PUT /api/albums/:albumId`

```js
{
    id: 2,
    title: "Album",
    artist: "",
    year: '',
}
```

  * `DELETE/api/albums/:albumId`

```js
{ message: "Successfully deleted" }
```

## Likes

* A user may view all likes on a song.

  * `GET /api/songs/`

```js
{ 
  songs: [
    {
      id: 1,
      title: "Rock",
      artist: "",
      album: "",
      length: "3:32",
      likes: 0
    },
  ]
}
```

  * `GET /api/songs/:songId`

```js
{
    id: 2,
    title: "Roll",
    artist: "",
    album: "",
    year: '',
    genre: '',
    likes: '',
    length: "2:59",
},
```

* A user may like and unlike a song

  * `POST /api/likes/`

```js
{ message: "Success" }
```

  * `DELETE /api/likes/:likeId`

```js
{ message: "Successfully deleted" }
```

## Playlists

* A user may view all of their playlists and select individual playlists.

  * `GET /api/users/playlists`

```js
{
    id: 1,
    title: "Playlist1",
    length: "2:59",
},
```

  * `GET /api/users/playlists/:playlistId`

```js
{
    id: 1,
    title: "Playlist1",
    length: "2:59",
    songs: []
},
```

* A user may add and remove songs from their playlists
  
  * `POST /api/playlists/`

```js
{
      id: 1,
      title: "Rock",
      artist: "",
      album: "",
      length: "3:32"
},
```

  * `DELETE /api/playlists/:songId`

```js
{ message: "Successfully deleted" }
```
  
