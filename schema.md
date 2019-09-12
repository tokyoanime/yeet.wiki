# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |      
| `fname`           | string    | not null, indexed         |      
| `lname`           | string    | not null, indexed         |      
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many` reviews
+ `has_many` businesses

## `businesses`
| column name       | data type | details                     |
|-----------------  |-----------|-----------------------      |
| `id`              | integer   | not null, primary key       |
| `business_name`   | string    | not null, indexed           |
| `address`         | string    | not null                    |
| `city`            | string    | not null, indexed           |
| `state`           | string    | not null, indexed           |
| `zipcode`         | integer   | not null, indexed           |
| `latitude`        | float     | not null, indexed           |
| `longitude`       | float     | not null, indexed           |
| `phone`           | integer   | default => null             |
| `business_url`    | string    | default => null             |
| `price_range`     | string    | not null, indexed           |
| `parking`         | boolean   | indexed, default => false   |
| `delivery`        | boolean   | indexed, default => false   |
| `takeout`         | boolean   | indexed, default => false   |
| `reservations`    | boolean   | indexed, default => false   |
| `first_category`  | string    | not null, indexed           |
| `second_category` | string    |                             |
| `third_category`  | string    |                             |
| `mo_hrs`          | string    |                             |
| `tu_hrs`          | string    |                             |
| `we_hrs`          | string    |                             |
| `th_hrs`          | string    |                             |
| `fr_hrs`          | string    |                             |
| `sa_hrs`          | string    |                             |
| `su_hrs`          | string    |                             |
| `owner_id`        | integer   | indexed, foreign key        |
| `created_at`      | datetime  | not null                    |
| `updated_at`      | datetime  | not null                    |

+ index on `[business_name, address, zipcode], unique: true`
+ index on `address, city, state, zipcode, latitude, longitude`
+ index on `price_range, parking, delivery, takeout, reservations`
+ index on `owner_id`
+ `owner_id` references users
+ `belongs_to` user
+ `has_many` reviews

## `reviews`
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `body`          | text      | not null                       |
| `rating`        | integer   | not null                       |
| `user_id`       | integer   | not null, indexed, foreign key |
| `business_id`   | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

+ index on `user_id`
+ index on `business_id`
+ `belongs_to` user
+ `belongs_to` business
+ `has_one` mark

## `marks`
| column name     | data type | details                             |
|-----------------|-----------|-------------------------------------|
| `id`            | integer   | not null, primary key               |
| `funny`         | boolean   | not null, boolean, default => false |
| `cool`          | boolean   | not null, boolean, default => false |
| `useful`        | boolean   | not null, boolean, default => false |
| `review_id`     | integer   | not null, indexed, foreign key      |
| `user_id`       | integer   | indexed, foreign key                |
| `created_at`    | datetime  | not null                            |
| `updated_at`    | datetime  | not null                            |

+ index on `funny`
+ index on `cool`
+ index on `useful`
+ index on `review_id`
+ index on `[user_id, review_id], unique: true`
+ `belongs_to` user
+ `belongs_to` review