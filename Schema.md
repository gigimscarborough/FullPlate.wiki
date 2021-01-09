Postgres Database Schema

|users   | data type  |  details |
|---|---|---|
|`id`  |integer   |not null, primary key   |
|`email`   | string  |not null, unique  |
|`first_name` |string   |not null   |
|`last_name`   |string   |not null   |
|`password_digest`   |string   |not null   |
|`session_token`   |string   |not null, unique, indexed   |
|`created_at`   |datetime  |not null   |
|`updated_at`   |datetime  |not null   |