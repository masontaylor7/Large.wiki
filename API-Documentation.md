# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Comments
A logged in user may create/update/delete one of their own comments, removing it from the list of visible comments without causing a refresh/redirect.
* POST /comments
* PUT/PATCH /comments/:id
* DELETE /comments/:id

## Likes
A logged in user can like or unlike a gamer-log or comment with visible confirmation without causing a refresh/redirect.
* POST /posts/:id/likes
* POST /comments/:id/likes
* DELETE /posts/:id/likes
* DELETE /comments/:id/likes