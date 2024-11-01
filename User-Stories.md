
## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality that is only available to logged in users 
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.




## Songs

### See All Songs

* As a logged in or logged out user I should be able to view all Songs:
  * When I am on the `/songs` page I should: 
    * Be able to view all of the songs available on the app


### Create/Upload Songs 

* As a logged in user I should be able to upload Songs:
  * When I am on the `/songs` page I should:
    * Be able to post/upload a song 
      * For everyone to listen and like
    * Be able to see that it is with the other songs on the main page (`/songs`)
      * When I am redirected to the main page so I know that it was successfully uploaded

### Update Songs

* As a logged in user I should be able to update a song I uploaded:
  * When I am on `/songs/:songid` I should:
    * Be able to update the song that I selected
      * So I can shorten it, extend it, or just edit it for people to listen 
    * See that it was updated within the main page or selection page
      * So that I know that the song was updated 


### Delete Songs

* As a logged in user I should be able to delete any songs I uploaded:
  * When I am on `/songs/:songid` I should:
    * Be able to delete any song that I personally uploaded
      * So that I don’t have to continue to see that it is available for everyone to view, whether it’s the song home page or the album it was added 
        into. It should be removed from both
    * See that it was deleted from the main page or selection page
      * So that I know no one is able to continue to view it or listen to it


## Albums 

### See All Albums

* As a logged in or logged out user I should be able to see all Albums:
  * When I am on `/albums` I should:
    * Be able to see any album that anyone has published
      * So that I can see what others have posted or what spotify has to offer
  * When I am on `/albums/:albumid` I should:
    * Be able to see a specific album a user or I have created
      *From a selection of albums that are available on the main album page


### Add Songs To Album 

* As a logged in user I should be able to add songs to an Album I created:
  * When I am on `/albums/:albumid/songs` I should:
    * Be able to add any song I have uploaded to the selected album
      * And seeing that it was added successfully to the album when the page refreshes and I navigate to the specific album again 
      * For everyone to view, user or non-user


### Remove Songs From Album

* As a logged in user I should be able to remove any song from the Album I created: 
  * When I am on `/albums/:albumid/:songid` I should:
    * Be able to remove a any song that I added into my album
      * So that the no one has access to the song when selecting that album
        * Or 
      * This will also delete the song from being able to be listened to and viewed by anyone else from the song or selected albums home page


### Delete Albums

* As a logged in user I should be able to delete an album that I created:
  * When I am on `/albums/:albumid` I should: 
    * Be able to delete a whole album that I created 
      * This will get rid of the album but not the songs
        * or
      * This will delete all the songs included in the album so that no one has access to them anymore



## Likes


### View Likes

* As a logged in or logged out user I should be able to view the likes on a song:
  * When I am on `/songs/:songid` I should:
    * Be able to see all the likes on any song that is in the 
      * (maybe) see who liked it


### Like A Song
* As a logged in user I should be able to like any song:
  * When I am on `/songs/:songid` I should:
    * Be able to like any song that is available on the main song page
      * Whether it be a song that I, a user, uploaded or another user has uploaded 
        * Or
      * Only being able to like a song that other users posted so being able to only view the likes on a songs I uploaded 


### Unlike A Song
* As a logged in user I should be able to unlike a song:
  * When I am on `/songs/:songid` I should: 
    * Be able to unlike any song that I previously liked
      * I shouldn’t be able to unlike any other song I didn’t previously submit a like to



## Playlist


### View Playlists

* As a logged in user I should be able to view my playlists:
  * When I am on `/playlists` I should:
    * Be able to view any playlist I have created




### Add A Song To Playlist

* As a logged in user I should be able to add songs to my playlist: 
  * When I am on `/songs/:songid` I should:
    * Be able to add that song to any playlist that I want
      * There should be a button that makes the adding of the selected song to any selected playlist, that I created, as smooth as possible
  * Or 
  * When I am on `/playlists/:playlistid` I should:
    * Be able to click an easy access button that lets me search for a song to add to the selected playlist


### Remove Song From Playlist

* As a logged in user I should be able to remove a song from my playlist:
  * When I am on `/playlists/:playlistid/:songid
` I should:
    * Be able to remove any song that is in the selected playlist
      * When selecting a song I should be able to have the ability to remove it from the playlist that I created and added it to



## Bonus

### WaveForms

* As a logged in or logged out user I should be able to see wave forms for a song
  * When I am listening to a song on `/song/:songid` I should:
    * Be able to see the waveforms of that song that is playing
      * So that the listening experience can also have a visualization portion that will allow the user to see how the song waves form in real time. 


### Search

* As a logged in or logged out user I should be able to search for any song
  * When I am on `/songs` I should: 
    * Be able to use a search bar located on the page to search for a song
      * As a user I want to be able to search for a song by artist or song name and see all results that match what I had searched for.




