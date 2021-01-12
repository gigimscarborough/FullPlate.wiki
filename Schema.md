Postgres Database Schema

|users   | data type  |  details |
|---|---|---|
|`id`  |integer   |not null, primary key   |
|`email`   | string  |not null, unique  |
|`first_name` |string   |not null   |
|`last_name`   |string   |not null   |
|`dining_city_id`   |integer   |not null   |
|`password_digest`   |string   |not null   |
|`session_token`   |string   |not null, unique, indexed   |
|`created_at`   |datetime  |not null   |
|`updated_at`   |datetime  |not null   |

|restaurant   | data type  |  details |
|---|---|---|
|`id`|integer|not null, primary key   |
|`name`|string|not null, indexed|
|`city_id`|integer|not null, foreign key|
|`address`|string|not null|
|`phone_number`|string|not null|
|`description`|text|not null|
|`opening-time`|time|not null|
|`closing_time`|time|not null|
|`rating`|decimal|not null, indexed |
|`price_range`|string|not null, indexed   |
|`cuisine_type`|string|not null, indexed   |
|`website_url`|text||
|`image_urls`|text||
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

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

|cities  | data type  |  details |
|---|---|---|
|`id`|integer|not null, primary key|
|`name`|integer|not null, indexed|
|`state`|integer|not null, indexed|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

|reviews  | data type  |  details |
|---|---|---|
|`id`|integer|not null, primary key|
|`restaurant_id`|integer|not null, indexed, foreign key|
|`author_id`|integer|not null, indexed, foreign key|
|`body`|text|not null|
|`visited`|date|not null |
|`rating`|integer|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

|favorites  | data type  |  details |
|---|---|---|
|`id`|integer|not null, primary key|
|`restaurant_id`|integer|not null, indexed, foreign key|
|`user_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|


(Wasn't sure if I needed a separate table for favorites)
