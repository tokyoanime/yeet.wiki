# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `businesses`
| column name     | data type | details                     |
|-----------------|-----------|-----------------------      |
| `id`            | integer   | not null, primary key       |
| `business_name` | string    | not null, indexed           |
| `address`       | string    | not null, indexed           |
| `city`          | string    | not null, indexed           |
| `state`         | string    | not null, indexed           |
| `zipcode`       | integer   | not null, indexed           |
| `latitude`      | float     | not null, indexed           |
| `longitude`     | float     | not null, indexed           |
| `phone`         | integer   |                             |
| `url`           | string    |                             |
| `price_range`   | string    | not null, indexed           |
| `parking`       | boolean   | indexed, default => false   |
| `delivery`      | boolean   | indexed, default => false   |
| `takeout`       | boolean   | indexed, default => false   |
| `reservations`  | boolean   | indexed, default => false   |
| `owner_id`      | integer   | indexed, foreign key        |
| `created_at`    | datetime  | not null                    |
| `updated_at`    | datetime  | not null                    |

+ index on `[business_name, address, zipcode], unique: true`
+ index on `address, city, state, zipcode, latitude, longitude`
+ index on `price_range, parking, delivery, takeout, reservations`
+ index on `owner_id`
+ `owner_id` references users

## `business_hours`
| column name          | data type | details                        |
|----------------------|-----------|--------------------------------|
| `id`                 | integer   | not null, primary key          |
| `business_id`        | integer   | not null, indexed, foreign key |
| `mon_lunch_open_hr`  | time      |                                |
| `mon_lunch_close_hr` | time      |                                |
| `mon_dinner_open_hr` | time      |                                |
| `mon_dinner_open_hr` | time      |                                |
| `tue_lunch_open_hr`  | time      |                                |
| `tue_lunch_close_hr` | time      |                                |
| `tue_dinner_open_hr` | time      |                                |
| `tue_dinner_open_hr` | time      |                                |
| `wed_lunch_open_hr`  | time      |                                |
| `wed_lunch_close_hr` | time      |                                |
| `wed_dinner_open_hr` | time      |                                |
| `wed_dinner_open_hr` | time      |                                |
| `thu_lunch_open_hr`  | time      |                                |
| `thu_lunch_close_hr` | time      |                                |
| `thu_dinner_open_hr` | time      |                                |
| `thu_dinner_open_hr` | time      |                                |
| `fri_lunch_open_hr`  | time      |                                |
| `fri_lunch_close_hr` | time      |                                |
| `fri_dinner_open_hr` | time      |                                |
| `fri_dinner_open_hr` | time      |                                |
| `sat_lunch_open_hr`  | time      |                                |
| `sat_lunch_close_hr` | time      |                                |
| `sat_dinner_open_hr` | time      |                                |
| `sat_dinner_open_hr` | time      |                                |
| `sun_lunch_open_hr`  | time      |                                |
| `sun_lunch_close_hr` | time      |                                |
| `sun_dinner_open_hr` | time      |                                |
| `sun_dinner_open_hr` | time      |                                |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `business_id, unique: true`

## `categories`
| column name       | data type | details                         |
|-------------------|-----------|---------------------------------|
| `id`              | integer   | not null, primary key           |
| `first_category`  | string    | not null, indexed               |
| `second_category` | string    |                                 |
| `third_category`  | string    |                                 |
| `business_id`     | integer   | not null, indexed, foreign key  |
| `created_at`      | datetime  | not null                        |
| `updated_at`      | datetime  | not null                        |

+ index on `business_id`
+ index on `first_category`

## `reviews`
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `body`          | string    | not null                       |
| `user_id`       | integer   | not null, indexed, foreign key |
| `business_id`   | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

+ index on `user_id`
+ index on `business_id`

## `marks`
| column name     | data type | details                             |
|-----------------|-----------|-------------------------------------|
| `id`            | integer   | not null, primary key               |
| `funny`         | string    | not null, boolean, default => false |
| `cool`          | string    | not null, boolean, default => false |
| `useful`        | string    | not null, boolean, default => false |
| `review_id`     | integer   | not null, indexed, foreign key      |
| `user_id`       | integer   | indexed, foreign key                |
| `created_at`    | datetime  | not null                            |
| `updated_at`    | datetime  | not null                            |

+ index on `funny`
+ index on `cool`
+ index on `useful`
+ index on `review_id`
+ index on `[user_id, review_id], unique: true`