# `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `name`        | string    | not null, indexed |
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

index on seller_id 
seller_id references users 