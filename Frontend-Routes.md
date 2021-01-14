## **Component Structure**
* Root
  *  App
      * NavBar
      * (main components)
      * Footer

## **Component Routes**
* `/`
  *  Landing Page
* `/signup`
  * Session Form
* `/login`
  * Session Form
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


