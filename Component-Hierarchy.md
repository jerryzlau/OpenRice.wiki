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
   * State: `user`, `reservations`, `reviews`, `favorites`(need to decide if a favorite table is needed)

## RestaurantSearch 
* `RestaurantSearchIndexContainer` + `RestaurantSearchIndex`
  * Route: `/#/`
  * State: `ui`
  * Components:
    * `RestaurantSearchIndexItem`
State: none (will be made with separate ajax)

## Restaurant 
* `RestaurantIndexContainer` + `RestaurantIndex`
  * Route: `/#/restaurantIndex
  * State: `restaurants`, `users`, `reservations`, `reviews`
  * Components: 
    * `RestaurantIndexItem`
      * State: `restaurant[:id]`, `user[:id]` (owner), `ui`
* `RestaurantShowContainer` + `RestaurantShow`
   * Route: `/#/restaurants/:restaurantId`
   * State: `restaurant[:id]`, `user[:id]` (customer && owner), `reservation[:id]`, `ui`, `reviews[:id]`
* `RestaurantFormContainer` + `RestaurantForm`
   * Route: `/#/restaurants/new`
   * State: `errors.restaurantForm`

## Reservation 

## Reviews