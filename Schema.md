# `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email  `         | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, index, unique   |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

# `products`

| column name  | data type | details                      |
|--------------|-----------|------------------------------|
| `id`           | integer   | not null, primary key        |
| `product_name` | string    | not null                     |
| `image`        | string    | not null                     |
| `start_price`  | integer   | not null                     |
| `seller_id`    | integer   | not null, index, foreign key |
| `location `    | string    | not null                     |
| `description`  | text      | not null                     |
| `created_at`   | datetime  | not null                     |
| `updated_at`   | datetime  | not null                     |

* index on `seller_id `
* `seller_id` references `users` 

# `bids`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id `         | integer   | not null, primary key |
| `product_id`  | integer   | not null, foreign key |
| `bidder_id `  | integer   | not null, foreign key |
| `bid_amount `  | integer   | not null |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* index on `product_id`
* `product_id` references `products `
* index on `bidder_id `
* `bidder_id` references `users `

# `reviews`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id `         | integer   | not null, primary key |
| `rating`      | integer   | not null              |
| `feedback`    | integer   | not null              |
| `reviewer_id` | integer   | not null, foreign key |
| `seller_id` | integer   | not null, foreign key |
| `created_at`  | datetime  | not null              |
| `updated_at ` | datetime  | not null              |

* `index` on `reviewer_id`
* `reviewer_id` references `users`
* `seller_id` references `users`

