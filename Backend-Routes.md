# API Backend Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users
Upon navigating to the application, current users may sign up to the application with a short form, or log onto their existing account.

### Get the Current User
Returns information about the current user in the session.

* GET /api/auth

### Log In a User
Logs in a current user with valid credentials and returns the current user's information.

* POST /api/auth/login

### Log Out a User
Log out the current user.

* GET /api/auth/logout

### Sign Up a User
Creates a new user, logs them in as the current user, and returns the current user's information.

* POST /api/auth/signup

## Pins & Categories
A logged in user may view all Pins, and has the ability to also create, update and delete one of their own Pins. A user that is not logged in may view all Pins and get all the details of any Pins.

### Get all Pins
Returns all products.

* GET /api/pins

### Get all Categories
Returns all categories.

* GET /api/categories

### Get all Pins by a specific Category
Returns all pins listed under the specified category.

* GET /api/pins/categories/:categoryId

### Get all Pins owned by the Current User
Returns all the pins created by the current user. Requires authorized user permission.

* GET /api/pins/current

### Get details of a Pins by Id
Returns the details of a pins by its specified id.

* GET /api/pins/:pinId

### Create a Pin
Creates and returns a new pin. Requires an authenticated logged in user.

* POST /api/pins

### Edit a Pin
Updates and returns an existing pin. Requires an authenticated & authorized user.

* PUT /api/pins/:pinId

### Delete a Pin
Deletes an existing pin. Requires an authenticated & authorized user.

* DELETE /api/pins/:pinId

## PinImages
needs description

### Add an Image to a Pin based on its Id
Creates and returns a new image for the pin specified by id.

* POST /api/pins/:pinId/images

### Delete an Image to a Pin
Deletes an existing image for a pin.

* DELETE /api/pins/:pinId/images/:imageId