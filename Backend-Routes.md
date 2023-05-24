# Backend Routes

## HTML
*  `GET` `/` - Home page of the app

## API Endpoints

### `users`

* `GET` `/api/users` - Gets the user information of displayed game review
* `POST` `/api/users` - Sign up

### `session`

* `GET` `/api/session` - Restore session
* `POST` `/api/session` - Log in
* `DELETE` `/api/session` - Log out

### `games`

* `GET` `/api/games` - Gets list of all games
* `GET` `/api/games/:id` - Returns specific game

### `cart`

* `GET` `/api/carts/:id` - Gets cart with related to current user games

### `review`

* `GET` `/api/reviews` - Gets all reviews
* `GET` `/api/reviews/:id` - Gets specific review
* `POST` `/api/reviews` - Creates a review
* `PATCH` `/api/reviews/:id` - Edit review
* `DELETE` `/api/reviews/:id` - Removes a review

