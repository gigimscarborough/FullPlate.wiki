## **Component Structure**
* Root
  *  App
      * NavBar
      * (main components)
      * Footer

## **Component Routes**
* `/`
  *  Landing Page
     * Signup/Login Modal Component
* `/restaurants`
  * RestaurantIndex
    * RestaurantIndexItem
* `/restaurants/:restaurantId`
  * RestaurantShow 
    * RestaurantIndexItem
    * ReviewsIndex
       * ReviewIndexItem
    * ReservationForm
    * FavoritesForm
* `/restaurants/:restaurantId/reviews/new`
  * ReviewForm
* `/users/:userId`
  * UserShow 
     ( can visit route when logged in with matching user id else redirect to 
      splash)
    * ReservationIndex
       * ReservationIndexItem
    * FavoritesIndex
       * FavoritesIndexItem
    * Review Index
       * ReviewIndexItem
* `/users/:userId/reviews/:reviewId/edit`
  * ReviewForm
* `/users/:userId/reservations/:reservationId/edit`
  * ReservationForm


