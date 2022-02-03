# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Businesses
* A logged in user may get, add, edit, and delete one of their own tasks without causing a refresh/redirect.
  * `GET /api/businesses`
  * `GET /api/businesses/<int:id>`
  * `POST /api/businesses`
  * `PUT /api/businesses/<int:id>`
  * `DELETE /api/businesses/<int:id>`

## Reviews
## Maps
## Categories