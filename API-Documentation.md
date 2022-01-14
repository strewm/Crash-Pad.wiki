# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user.

## Listings
* A logged in user may get, add, edit, and delete one of their own rentals without causing a refresh/redirect.
  * `GET /listings`
  * `POST /listings`
  * `PUT /listings/:id`
  * `DELETE /listings/:id`

## BONUS: Images
* A logged in user may get, add, edit, and delete their own amenities on a listing that belongs to them without causing a refresh/redirect.
  * `GET /listings/images`
  * `POST /listings/images`
  * `PUT /listings/images/:id`
  * `DELETE /listings/images/:id`

## BONUS: Amenities
* A logged in user may get, add, edit, and delete their own amenities on a listing that belongs to them without causing a refresh/redirect.
  * `GET /listings/amenities`
  * `POST /listings/amenities`
  * `PUT /listings/amenities/:id`
  * `DELETE /listings/amenities/:id`