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

If user is not logged in, the user login and sign up buttons will display on a splash page. If the user IS logged in, they will be redirected to a "/" view exclusively for logged in users. The logged in "/" view will allow users to search for businesses and see suggested businesses.

  * `GET /`

## Logged In Views
### `/businesses`

If user is not logged in, the user login and sign up buttons will display on a splash page. If the user IS logged in, they will be redirected to a "/" view exclusively for logged in users. The logged in "/" view will allow users to search for businesses and see suggested businesses.

  * `GET /`