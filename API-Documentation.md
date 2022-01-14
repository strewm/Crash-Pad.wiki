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
  * `GET /listings/:listingId/images`
  * `POST /listings/:listingId/images`
  * `PUT /listings/:listingId/images/:id`
  * `DELETE /listings/:listingId/images/:id`

## BONUS: Amenities
* A logged in user may get, add, edit, and delete their own amenities on a listing that belongs to them without causing a refresh/redirect.
  * `GET /listings/:listingId/amenities`
  * `POST /listings/:listingId/amenities`
  * `PUT /listings/:listingId/amenities/:id`
  * `DELETE /listings/:listingId/amenities/:id`