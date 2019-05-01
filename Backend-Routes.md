## HTML
* `GET/` `StaticPagesController#root`
***
## API Endpoints
### `users`
* `GET /api/users` returns the user information including groups they are a part of and events they have attended
* `POST /api/users` - sign-up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `events`
* `GET /api/events` - returns the relevant events (filtered out those that have already passed)
* `GET /api/events/:eventId` - returns the event, attendees and host group
* `POST /api/events` - creates an event
* `PATCH /api/events/:eventId` - edit an event
* `DELETE /api/events/:eventId` - remove an event
### `comments`
* `GET /api/events/:eventId/comments` - gets all comments for a given event
* `POST /api/comments` - creates a comment
* `DELETE /api/comments` - removes a comment
### `groups`
* `GET /api/groups` - gets all groups filtered by data
* `GET /api/groups/:groupId` - show a particular group and members and events of that group
* `POST /api/groups` - create a new group
* `EDIT /api/groups/:groupId` - edit a group that you are the creator of
* `DELETE /api/groups/:groupId` - delete a group that you own