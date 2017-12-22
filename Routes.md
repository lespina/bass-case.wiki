# Routes
## Frontend Routes
* `/login`
* `/signup`
* `/stream` - song feed, homepage
* `/users/:userId` - user show page
* `/songs/new` - upload a song
* `/songs/:songId` - song show page

## API Endpoints

### `users`
* `GET /api/users/:id` - returns user information for user show page (including associated songs, etc...) 
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### `songs`
* `GET /api/songs` - returns all songs to use in feed display (may need to change this later as database grows)
* `GET /api/songs/:id` - returns song information for song show page (including associated comments, etc...)
* `POST /api/songs/` - create a song
* `PATCH /api/songs/:id` - edit a song
* `DELETE /api/songs/:id` - remove a song

### `comments`
* `POST /api/comments` - create a comment
* `DELETE /api/comments/:id` - delete a comment