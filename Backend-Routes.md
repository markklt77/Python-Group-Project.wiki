# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Songs

* A user may view all songs and get individual songs to play.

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

  * `GET /api/songs/:songId`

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

* A user may upload songs

  * `POST /api/songs`

* A user may update and delete their uploaded songs
  
  * `PUT /api/songs/:songId`
  * `DELETE /api/songs/:songId`

## Albums

* A user may view all albums and get individual albums.

  * `GET /api/albums/`
  * `GET /api/albums/:albumId`

* A user may add songs to an album they created

  * `POST /api/albums/:albumId/songs`

* A user may update and delete their uploaded albums
  
  * `PUT /api/albums/:albumId`
  * `DELETE/api/albums/:albumId`

## Likes

* A user may view all likes on a song.

  * `GET /api/songs/`
  * `GET /api/songs/:songId`

* A user may like and unlike a song

  * `POST /api/likes/`
  * `DELETE /api/likes/:likeId`

## Playlists

* A user may view all of their playlists and select individual playlists.

  * `GET /api/users/playlists`
  * `GET /api/users/playlists/:playlistId`

* A user may add and remove songs from their playlists
  
  * `POST /api/playlists/`
  * `DELETE /api/playlists/:songId`
  
