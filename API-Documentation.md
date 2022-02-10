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
* A logged in member user may get, add, edit, and delete reviews.

  * `GET /api/businesses/<int:id>/reviews`
  * `POST /api/businesses/<int:id>/reviews`
  * `PATCH /api/businesses/<int:id>/reviews/<int:id>`
  * `DELETE /api/businesses/<int:id>/reviews/<int:id>`

## Photos
* A logged in member user may get and add photos.
  * `GET /api/businesses/<int:id>/photos`
  * `POST /api/photos/new`

* A logged in admin user may get, add, and delete photos.
  * `GET /api/businesses/<int:id>/photos`
  * `POST /api/photos/new`
  * `DELETE /api/photos/delete/<int:id>`

 