# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `profile_pic_url` | string    | default => null           |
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
| `address`       | string    | not null                    |
| `city`          | string    | not null, indexed           |
| `state`         | string    | not null, indexed           |
| `zipcode`       | integer   | not null, indexed           |
| `latitude`      | float     | not null, indexed           |
| `longitude`     | float     | not null, indexed           |
| `phone`         | integer   | default => null             |
| `business_url`  | string    | default => null             |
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
| `mon_lunch_open_hr`  | time      | default => null                |
| `mon_lunch_close_hr` | time      | default => null                |
| `mon_dinner_open_hr` | time      | default => null                |
| `mon_dinner_open_hr` | time      | default => null                |
| `tue_lunch_open_hr`  | time      | default => null                |
| `tue_lunch_close_hr` | time      | default => null                |
| `tue_dinner_open_hr` | time      | default => null                |
| `tue_dinner_open_hr` | time      | default => null                |
| `wed_lunch_open_hr`  | time      | default => null                |
| `wed_lunch_close_hr` | time      | default => null                |
| `wed_dinner_open_hr` | time      | default => null                |
| `wed_dinner_open_hr` | time      | default => null                |
| `thu_lunch_open_hr`  | time      | default => null                |
| `thu_lunch_close_hr` | time      | default => null                |
| `thu_dinner_open_hr` | time      | default => null                |
| `thu_dinner_open_hr` | time      | default => null                |
| `fri_lunch_open_hr`  | time      | default => null                |
| `fri_lunch_close_hr` | time      | default => null                |
| `fri_dinner_open_hr` | time      | default => null                |
| `fri_dinner_open_hr` | time      | default => null                |
| `sat_lunch_open_hr`  | time      | default => null                |
| `sat_lunch_close_hr` | time      | default => null                |
| `sat_dinner_open_hr` | time      | default => null                |
| `sat_dinner_open_hr` | time      | default => null                |
| `sun_lunch_open_hr`  | time      | default => null                |
| `sun_lunch_close_hr` | time      | default => null                |
| `sun_dinner_open_hr` | time      | default => null                |
| `sun_dinner_open_hr` | time      | default => null                |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `business_id, unique: true`

## `categories`
| column name       | data type | details                         |
|-------------------|-----------|---------------------------------|
| `id`              | integer   | not null, primary key           |
| `first_category`  | string    | not null, indexed               |
| `second_category` | string    | default => null                 |
| `third_category`  | string    | default => null                 |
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

## `pictures`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `pic_url`     | string    | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `review_id`   | integer   | not null, indexed, foreign key |
| `business_id` | integer   | not null, indexed, foreign key |
| `comment`     | string    | default => null                |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ index on `user_id, review_id, business_id`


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