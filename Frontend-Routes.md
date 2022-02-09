# User-facing routes

### `/login`

This page displays a login form with email and password

  * `GET /login`
  * `POST /login`

### `/signup`

This page displays a signup form with username, email, and password

  * `GET /signup`
  * `POST /signup`

### `/`

If user is not logged in, the user login and sign up buttons will display on a splash page and the add a business/search/category buttons will redirect to the login form. If the user IS logged in, they will be redirected to a "/" view exclusively for logged in users. The logged in "/" view will allow users to search for businesses by search input or category and see suggested businesses.

  * `GET /`

## Logged In Views
### `/businesses`

Allow users to view a list of businesses sorted alphabetically.

  * `GET /businessess`

### `/businesses/<int:id>`

Allow users to view a specific business' page that displays images, reviews, and other relevant business information

  * `GET /businessess/<int:id>`
  * `GET /businessess/<int:id>/photos/upload`
  * `GET /businessess/<int:id>/photos`
  * `GET /businessess/<int:id>/reviews/new`
  * `GET /businesses/edit/<int:id>`
  * `GET /businessess/<int:id>/reviews/<int:id>/edit`
