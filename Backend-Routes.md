# **Backend Routes**
***
### **HTML**
***
* `GET/` `StaticPagesController#root`
### **API Endpoints**
***
### `users`
* `POST /api/users`-sign up
### `session`
* `POST /api/session`-log in
* `DELETE /api/session`-log out
### `restaurant`
* `GET /api/restaurants`- return a index of restaurants
* `GET /api/restaurants/:id`- restaurant show page
* `GET /api/search`- returns a custom search of restaurants
### `reservations`
* `GET /api/reservations`- shows a users reservation index
* `POST /api/reservations`- make a reservation
* `PATCH /api/reservations/:id`- update a reservation
* `DELETE /api/reservations/:id`- delete a reservation
### `reviews`
* `GET /api/reviews`- get a list of reviews for a restaurant
* `POST /api/reviews`- create a review
* `PATCH /api/reviews/:id`- update a review
* `DELETE /api/reviews/:id`- delete a review
### `favorites` 
* `POST /api/favorites`- create a favorite
* `DELETE /api/favorites/:id`- remove a favorite