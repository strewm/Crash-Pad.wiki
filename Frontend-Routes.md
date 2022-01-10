# User-facing routes

## `/login`

This page displays a login form with username/email and password:

  * `GET /users/login`
  * `POST /users/login`

## `/signup`

This page displays a signup form with username, email, and password

  * `GET /users/signup`
  * `POST /users/signup`

## `/`

If user is not logged in, the home, login, and sign up buttons will display in the navigation bar on a splash page.

If the user IS logged in, the user home and profile dropdown will display in the navigation bar on a home page. The profile dropdown will contain a log out button that will terminate the user's session and redirect to the homepage. The user will see a display of all site listings, and will be able to navigate to a /listings route to see their own listings.

  * `GET /`
  * `POST /users/logout`


## API Routes on `/`
  * `GET /tasks`
  * `POST /tasks`
  * `PUT /tasks/:id`
  * `PATCH /tasks/:id`
  * `DELETE /tasks/:id`
  * `POST /lists`
  * `PUT /lists/:id`
  * `DELETE /lists/:id`
  * `GET /tasks/:id/comments`
  * `POST /comments`
  * `PUT /comments/:id`
  * `DELETE /comments/:id`
  * `GET /contacts`
  * `POST /contacts`
  * `DELETE /contacts/:id`

