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
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `business_name` | string    | not null, indexed     |
| `categories`    | string    | not null, indexed     |
| `address`       | string    | not null, indexed     |
| `city`          | string    | not null, indexed     |
| `state`         | string    | not null, indexed     |
| `zipcode`       | integer   | not null, indexed     |
| `phone`         | integer   |                       |
| `url`           | string    |                       |
| `owner_id`      | integer   | indexed, foreign key  |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |

+ index on `[business_name, address, zipcode], unique: true`
+ index on `categories`
+ index on `address`
+ index on `city`
+ index on `state`
+ index on `zipcode`
+ index on `owner_id`
+ `owner_id` references users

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