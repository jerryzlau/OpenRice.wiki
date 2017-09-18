#API Endpoints
## `users`
* `GET /api/users` - returns the user information for the User Search feature
* `POST /api/users` - sign up

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `restaurants`
* `POST /api/restaurants` - create a restaurant
* `GET /api/restaurants` - return relevant restaurants(params/data)
* `GET /api/restaurants/:id` - return a restaurant
* `PATCH /api/restaurants/:id` - update a restaurant's info

## `reservations` (very confused on how to do this)
* `POST /api/restaurants/:id/reservations` - create a reservation
* `GET /api/restaurants/:id/reservations` - return a reservation for restaurant (Owner View)
* `GET /api/users/:id/reservations/:id` - return a reservation for user 
* `PATCH /api/reservations/:id` - update a reservation
* `DELETE /api/reservations/:id` - Destroy a reservation

## `reviews`
* `POST /api/restaurants/:id/reviews` - create a review 
* `GET /api/restaurants/:id/reviews` - return relevant reviews(params/data)
* `GET /api/reviews` - return all reviews 
* `GET /api/reviews/:id` - return a review 
* `PATCH /api/reviews/:id` - update a review
* `DELETE /api/reviews/:id` - Destroy a review

## `favorites`
* `POST /api/restaurants/:id/favorites` - like a restaurant
* `GET /api/restaurants/:id/favorites` - get all favorites to count how many likes
* `DELETE /api/favorites/:id` - unlike a restaurant

