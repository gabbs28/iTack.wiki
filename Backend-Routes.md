# API Backend Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users
Upon navigating to the application, current users may sign up to the application with a short form, or log onto their existing account.

### Get the Current User
Returns information about the current user in the session.


* GET /api/auth

* POST /api/auth/login

* GET /api/auth/logout

* POST /api/auth/signup

* GET /api/pins

* GET /api/pins/current

* GET /api/pins/:pinId

* GET /api/pins/:pinId/comment

* POST /api/pins

* POST /api/pins/:pinId/comment

* POST /api/pins/:pinId/favorite

* POST /api/pins/:pinId/tags

* POST /api/pins/:pinId/tags/:tagId

* PUT /api/pins/:pinId

* DELETE /api/pins/:pinId

* DELETE /api/pins/:pinId/favorite

* DELETE /api/pins/:pinId/tags

* DELETE /api/pins/:pinId/tags/:tagId

* GET /api/boards

* GET /api/boards/current

* GET /api/boards/:boardId

* POST /api/boards

* PUT /api/boards/:boardId

* DELETE /api/boards/:boardId

* GET /api/comments/:commentId

* PUT /api/comments/:commentId

* DELETE /api/comments/:commentId

* GET /api/favorites/current

* GET /api/tags

* GET /api/tags/:tagId

* POST /api/tags

* PUT /api/tags/:tagId

* DELETE /api/tags/:tagId