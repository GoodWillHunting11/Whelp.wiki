# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Businesses
* A logged in member user may get and add businesses.
  * `GET /api/businesses`
  * `GET /api/businesses/<int:id>`
  * `POST /api/businesses`

* A logged in admin user may get, add, edit, and delete businesses.
  * `GET /api/businesses`
  * `GET /api/businesses/<int:id>`
  * `POST /api/businesses`
  * `PATCH /api/businesses/<int:id>`
  * `DELETE /api/businesses/<int:id>`

## Reviews
* A logged out member user may get reviews.
  * `GET /api/reviews`

* A logged in member user may get, add, edit, and delete reviews.
  * `GET /api/reviews`
  * `POST /api/reviews`
  * `PATCH /api/reviews/<int:id>`
  * `DELETE /api/reviews/<int:id>`

## Maps
## Categories