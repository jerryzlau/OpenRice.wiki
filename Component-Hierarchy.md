## Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`

## NavBar
* `NavBar`
  * Components: 
    * `SessionButtonsContainer` + `SessionButtons`
       * State: `session`
    * `CurrentLocation`
       
**Note:** All other components are rendered inside of `MainPage`

## Session 
* `SessionButtonContainer` + `SessionButtons`
   * Routes: `/#/signup`, `/#/login`
   * State: `errors.login`

## UserProfile
* `ProfileContainer` + `UserIndex`
   * Route: `/#/users/:userId`
   * State: `user`, `reservations`, `reviews`, `favorites`
   * Components: 
     * `UpcomingReservations` + `ReservationsEdit` + `ReservationsDestroy`
       * State: `reservatons[:id]`, `user[:id]`
       * Components: 
         * `ReservationsEdit` + `ReservationsDestroy`
           * Routes: `/#/users/:userId/:reservations[:id]
           * State: `reservatons[:id]`, `user[:id]`

     * `History`(Past Reservations) + `ReviewsNew` + `ReviewsEdit` + `ReviewsShow` (Add this to wireframes!!)
       * State: `restaurants[:id]`, `user[:id]`, `reservations[:id]`
       * Components:
         * `ReviewsNew`
            * Routes: `/#/users/:userId/reviews/new`
            * State: `users[:id]`
         * `ReviewsEdit` + `ReviewsShow`
            * Routes: `/#/users/:reviewsId`
            * State: `reviews[:id]`

     * `FavoritesShow` + FavoriteDestroy`
       * Routes: `/#/users/:userId/:favorites[:id]
       * State: `restaurant[:id]`, `user[:id]`, `favorites[:id]`

## RestaurantSearch 
* `RestaurantSearchIndexContainer` + `RestaurantSearchIndex`
  * Route: `/#/`
  * State: `ui`
  * Components:
    * `RestaurantSearchIndexItem`
State: none (will be made with separate ajax)

## Restaurant 
* `RestaurantFormContainer` + `RestaurantForm`
   * Route: `/#/restaurants/new`
   * State: `errors.restaurantForm`

* `RestaurantIndexContainer` + `RestaurantIndex` (Add this to wireframes!!)
  * Route: `/#/restaurantIndex
  * State: `restaurants`, `users`, `reservations`, `reviews`
  * Components: 
    * `RestaurantIndexItem`
      * State: `restaurant[:id]`, `user[:id]` (owner), `ui`

* `RestaurantShowContainer` + `RestaurantShow`
   * Route: `/#/restaurants/:restaurantId`
   * State: `restaurant[:id]`, `user[:id]` (customer && owner), `reservations[:id]`, `ui`, `reviews[:id]`
   * Components: 
     * `RestaurantInfo` + `RestaurantAbout`
        * Routes: `/#/restaurants/:restaurantId`
        * State: `restaurants[:id]`
     * `ReservationsNew`
        * Routes: `/#/restaurants/:restaurantsId`
        * State: `restaurants[:id]`, `users[:id]`, `reservations[:id]`
     * `RestaurantReviewsShow`
        * Routes: `/#/restaurants/:restaurantsId`
        * State: `restaurants[:id]

#Components that only exist as part of another page
## Reservation 
* `ReservationsFormContainer` + `ReservationsNew`
   * Routes: `/#/reservations/new`
   * State: `restaurants[:id]`, `users[:id]`, `reservations[:id]`

* `ReservationsEdit` + `ReservationsDestroy` (edit and destroy can only be done in user profile)
   * Routes: `/#/users/:userId/reservations/reservations[:id]`
   * State: `reservations[:id]`, `users[:id]`

## Reviews
* `ReviewsNew`
   * Routes: `/#/reviews/new`
   * State: `users[:id]`, `restaurants[:id]`

* `ReviewsShow` 
   * Routes: `/#/reviews/:reviewId`
   * State: `restaurants[:id]`, `users[:id]`
   