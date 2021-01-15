## **Component Structure**
* Root
  *  App
      * NavBar
      * (main components)
      * Footer

## **Component Routes**
* `/`
  *  Landing Page
     * SplashNavBar
        * SplashNavBarLoggedInItems/SplashNavBarLoggedOutItems
     * Signup/Login ModalComponent
* `/restaurants`
  * SplashNavBar
    * SplashNavBarItems
  * RestaurantIndex
    * RestaurantIndexItem
* `/restaurants/:restaurantId`
  * SearchNavBar
    * SearchNavBarItems
  * RestaurantShow 
    * RestaurantIndexItem
    * ReviewsIndex
       * ReviewIndexItem
    * ReservationForm
    * FavoritesForm
* `/restaurants/:restaurantId/reviews/new`
  * SearchNavBar
    * SearchNavBarItems
  * ReviewForm
* `/users/:userId`
  *SearchNavBar
     *SearchNavBarItems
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
  * SearchNavBar
    * SearchNavBarItems
  * ReviewForm
* `/users/:userId/reservations/:reservationId/edit`
  * SearchNavBar
    * SearchNavBarItems
  * ReservationForm


