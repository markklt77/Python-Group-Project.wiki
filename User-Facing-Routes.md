Template:

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

This page displays the ten most recent Songs, as well as a navigation bar with login/signup or logout buttons.  Each Song has an update and delete button _if it belongs to the currently logged in user_.  Logged in users can Like the Songs on this page.

* `GET /`
* `POST /songs/:id`
* `DELETE /songs/:id`

## `/songs`

This page displays a form with which a logged in user can upload a new Song, as well as a navigation bar with login/signup or logout buttons.

* `POST /songs`

## `/songs/:id`

This page displays individual Songs, as well as a navigation bar with login/signup or logout buttons.  If the logged in user owns the Song, this page also displays an update and delete button.  Logged in users can Like the Song and add to a Playlist on this page.  The logged in owners of those Playlists can update or delete them.

* `GET /song/:id`
* `POST /song/:id`
* `DELETE /song/:id`