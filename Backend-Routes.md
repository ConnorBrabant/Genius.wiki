### HTML
GET / StaticPagesController #root
API Endpoints
### Users 
GET /api/users - retrieves user information
POST /api/users - signs up a new user 
### Session
POST /api/session - user login 
DELETE /api/session - user logout
### Tracks
GET /api/tracks - returns information of a specific track
POST /api/tracks - creates a new track
PATCH /api/tracks/:id - edit an existing track
DELETE /api/tracks/:id - delete a track
### Annotations
GET /api/tracks/:id/annotations - add user to server\
POST /api/tracks/:id/annotations - adds a new annotation to a track\
PATCH /api/tracks/:id/annotations/:id - edit an existing annotation on a track\
DELETE /api/tracks/:id/annotations/:id - delete an annotation\
### Comments
GET /api/tracks/:id/annotations/:id/comments - returns list of comments on an annotation\
POST /api/tracks/:id/annotations/:id/comments - adds a comment to an annotation\
PATCH /api/tracks/:id/annotations/:id/comments/:id - updates a comment on an annotation\
DELETE /api/tracks/:id/annotations/:id/comments/:id - deletes a comment from an annotation\
POST /api/tracks/:id/annotations/:id/comments/:id/comments - adds a comment to an existing comment\
PATCH /api/tracks/:id/annotations/:id/comments/:id/comments/:id - updates a comment on a comment\
DELETE /api/tracks/:id/annotations/:id/comments/:id/comments/:id - deletes a comment from a comment\
### Upvotes 
POST /api/POST /api/tracks/:id/annotations/:id - upvotes an annotation\
DELETE /api/tracks/:id/annotations/:id/annotations/:id - removes an upvote from an annotation\
POST /api/POST /api/tracks/:id/comments/:id - upvotes a comment\
DELETE /api/tracks/:id/annotations/:id/comments/:id - removes an upvote from a comment\