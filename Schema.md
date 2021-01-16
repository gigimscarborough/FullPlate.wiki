Postgres Database Schema

|users   | data type  |  details |
|---|---|---|
|`id`  |integer   |not null, primary key   |
|`email`   | string  |not null, unique, indexed  |
|`first_name` |string   |not null   |
|`last_name`   |string   |not null   |
|`dining_city_id`   |integer   |not null   |
|`password_digest`   |string   |not null   |
|`session_token`   |string   |not null, unique, indexed   |
|`created_at`   |datetime  |not null   |
|`updated_at`   |datetime  |not null   |
* a `user` has many `reservations`
* a `user` has many `reviews`
* a `user` has many `favorites`
* `users` belong to a `city`
* index on `session_token, unique: true`
* index on `email, unique:true`
* index on `dining_city_id`
* `dining_city_id` references `cities`


|restaurant   | data type  |  details |
|---|---|---|
|`id`|integer|not null, primary key   |
|`name`|string|not null, indexed|
|`city_id`|integer|not null, indexed, foreign key|
|`address`|string|not null|
|`phone_number`|string|not null|
|`description`|text|not null|
|`opening-time`|time|not null|
|`closing_time`|time|not null|
|`price_range`|string|not null, indexed   |
|`cuisine_type`|string|not null, indexed   |
|`website_url`|text||
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* a `restaurant` has many `reservations`
* a `restaurant` has many `reviews`
* a `restaurant` has many `favorites`
* `restaurants` belong to a `city`
* `city_id` references `cities`
* index on `city_id`
* index on `name`
* index on `price_range`
* index on `cuisine_range`


-can't decide whether to use integer, float of decimal for rating

|reservations   | data type  |  details |
|---|---|---|
|`id`|integer|not null, primary key   |
|`restaurant_id`|integer|not null, indexed foreign key|
|`guest_id`|integer|not null, indexed, foreign key|
|`guest_count`|integer|not null|
|`date`|date|not null|
|`time`|time|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `reservations` belong to a `restaurant`
* `reservations` belong to a `user`
* `guest_id` references `users`
* `restaurant_id` references `restaurants`
* index on `guest_id`
* index on `restaurant_id`


|cities  | data type  |  details |
|---|---|---|
|`id`|integer|not null, primary key|
|`name`|string|not null, indexed|
|`state`|string|not null, indexed|
|`country`|string|not null|
|`neighborhood`|string|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* a `city` has many `restaurants`
* a `city` has many `users`
* index on `name`
* index on `state`

|reviews  | data type  |  details |
|---|---|---|
|`id`|integer|not null, primary key|
|`restaurant_id`|integer|not null, indexed, foreign key|
|`author_id`|integer|not null, indexed, foreign key|
|`body`|text|not null|
|`visited`|date|not null |
|`food_rating`|integer|not null|
|`service_rating`|integer|not null|
|`ambience_rating`|integer|not null|
|`value_rating`|integer|not null|
|`overall_rating`|integer|not null|
|`rating`|integer|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* a `review` belongs to `restaurants`
* a `review` belongs to `users`
* index on `restaurant_id`
* index on `author_id`
* `restaurant_id` references `restaurants`
* `author_id` references `users`

|favorites  | data type  |  details |
|---|---|---|
|`id`|integer|not null, primary key|
|`restaurant_id`|integer|not null, indexed, foreign key|
|`user_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* a `favorite` belongs to `restaurants`
* a `favorite` belongs to `users`
* index on `restaurant_id`
* index on `user_id`
* `restaurant_id` references `restaurants`
* `user_id` references `users`



(Wasn't sure if I needed a separate table for favorites)
