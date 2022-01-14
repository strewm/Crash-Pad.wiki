# User-facing routes

## `/login`

This page displays a login form with username/email and password:

  * `GET /login`
  * `POST /login`

## `/signup`

This page displays a signup form with username, email, and password

  * `GET /signup`
  * `POST /signup`

## `/`

If user is not logged in, the home, login, and sign up buttons will display in the navigation bar on a splash page.

If the user IS logged in, the user home and profile dropdown will display in the navigation bar on a home page. The profile dropdown will contain a log out button that will terminate the user's session and redirect to the homepage. The user will see a display of all site listings.

  * `GET /`
  * `POST /users/logout`


## API Routes on `/`
  * `GET /listings`
  * `POST /listings`
  * `PUT /listings/:id`
  * `DELETE /listings/:id`

## BONUS: API Routes on `/`
  * `GET /listings/amenities`
  * `POST /listings/amenities`
  * `PUT /listings/amenities/:id`
  * `DELETE /listings/amenities/:id`
  * `GET /listings/images`
  * `POST /listings/images`
  * `PUT /listings/images/:id`
  * `DELETE /listings/images/:id`

