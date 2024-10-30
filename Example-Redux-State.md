# Example Redux State

```javascript
{
   users: {
      1: {
         id: 1,
         username: "Demo",
         email: "demo@aa.io"
      },
   },
   albums: {
      1: {
         id: 1,
         title: "Album1",
         description: "",
         song_ids: [1, 2, 3, 4]
      },
      2: {
         id: 2,
         title: "Album2",
         description: "",
         song_ids: [5, 6, 7, 8]
      },
   },
   songs: {
      1: {
         id: 1,
         title: "Song1",
         liked: false,
         album_id: 1
      },
      2: {
         id: 2,
         title: "Song2",
         liked: true,
         album_id: 1
      },
      3: {
         id: 3,
         title: "Song3",
         description: "",
         liked: true,
         album_id: 1
      },
      4: {
         id: 4,
         title: "Song4",
         liked: false,
         album_id: 1
      },
      5: {
         id: 5,
         title: "Song5",
         liked: true,
         album_id: 2
      },
      6: {
         id: 6,
         title: "Song6",
         liked: false,
         album_id: 2
      },
      7: {
         id: 7,
         title: "Song7",
         liked: false,
         album_id: 2
      },
      8: {
         id: 8,
         title: "Song8",
         liked: false,
         album_id: 2
      },
   },
   session: {
      user: {
         id: 1,
         name: 'Demo'
      }
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Title cannot exceed 20 characters in length"
      ]
}
```