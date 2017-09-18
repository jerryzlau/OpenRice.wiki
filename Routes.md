#API Endpoints
## `users`
* `GET /api/users` - returns the user information for the User Search feature
* `POST /api/users` - sign up

## `restaurants`
* `POST /api/restaurants` - create a restaurant
* `GET /api/restaurants` - return relevant restaurants(params/data)
* `GET /api/restaurants/:id` - return a restaurant
* `PATCH /api/restaurants/:id` - update a restaurant's info

## `reservations` (very confused on how to do this)
* `POST /api/restaurants/reservations` - create a reservation
* `GET /api/reservations` - return relevant reservations(params/data)
* `GET /api/restaurants/reservations/:id` - return a reservation for restaurant (Owner View)
* `GET /api/users/reservations/:id` - return a reservation for user 
* `PATCH /api/users/reservations/:id` - update a reservation
* `DELETE /api/reservations/:id` - Destroy a reservation

## `reviews`
* `POST /api/users/restaurants/reviews` - create a review 
* `GET /api/restaurants/reviews` - return relevant reviews(params/data)
* `GET /api/users/restaurants/:id` - return a review 
* `PATCH /api/users/restaurants/:id` - update a review
* `DELETE /api/users/restaurants/:id` - Destroy a review

## `favorites`
* `POST /api/users/favorites` - like a restaurant
* `GET /api/favorites` - get all favorites to count how many likes
* `DELETE /api/favorites/:id` - unlike a restaurant

