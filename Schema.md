Postgres Database Schema 

## `users` 

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `email`           | string    | not null, unique, indexed |
| `name`            | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | timestamp | not null                  |
| `modified_at`     | timestamp | not null                  |
 
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_one shopping session`
* `has_many reviews`

## `shopping session` 

| column name  | data type | details                            |
|--------------|-----------|------------------------------------|
| `id`         | bigint    | not null, primary key              |
| `user_id`    | bigint    | default null, foreign key, indexed |
| `total`      | decimal   | not null, default '0.00'           |
| `created_at` | timestamp | not null                           |
| `modified_at`| timestamp | not null                           |

* unique key `session_index` (`id`,`user_id`)
* foreign key  `user_id`
* `belongs_to users`
* `has_many cart_items`

## `cart_item`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `session_id`  | bigint    | not null, foreign key, indexed |
| `product_id`  | bigint    | not null, foreign key, indexed |
| `quantity`    | int       | not null                       |
| `created_at`  | timestamp | not null                       |
| `modified_at` | timestamp | not null                       |

* foreign key `session_id`
* foreign key `product_id`
* `belongs_to shopping_session`
* `belongs_to product`

## `product` 

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | bigint    | not null, primary key |
| `name`        | string    | not null              |
| `desc`        | text      |                       |
| `price`       | decimal   | not null              |
| `created_at`  | timestamp | not null              |
| `modified_at` | timestamp | not null              |

* `has_many shopping_sessions`
* `has_many reviews`

## `order_items` 

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `order_id`    | bigint    | not null, foreign key, indexed |
| `product_id`  | bigint    | not null, foreign key, indexed |
| `created_at`  | timestamp | not null                       |
| `modified_at` | timestamp | not null                       |

* foreign key `order_id`
* foreign key `product_id`
* `belongs_to product`
* `belongs_to order_details`

## `order_details` 

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `user_id`     | bigint    | not null, foreign key, indexed |
| `payment_id`  | bigint    | not null, foreign key, indexed |
| `total`       | decimal   | not null, default '0.00'       |
| `created_at`  | timestamp | not null                       |
| `modified_at` | timestamp | not null                       |

* foreign key `user_id`
* foreign key `payment_id`
* `belongs_to user`
* `belongs_to payment details`

## `payment_details`

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | bigint    | not null, primary key          |
| `order_id`     | bigint    | not null, foreign key, indexed |
| `amount`       | decimal   | not null, default '0.00'       |
| `status`       | varchar   | not null, default 'unpaid'     |
| `payment_type` | varchar   | not null                       |
| `created_at`   | timestamp | not null                       |
| `modified_at`  | timestamp | not null                       |

* foreign key `order_id`
* `belongs_to order_details`

## `reviews`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `review`      | text      | not null                       |
| `user_id`     | bigint    | not null, foreign key, indexed |
| `product_id`  | bigint    | not null, foreign key, indexed |
| `rating`      | integer   | not null                       |
| `created_at`  | timestamp | not null                       |
| `modified_at` | timestamp | not null                       |

* foreign key `user_id`
* foreign key `product_id`
* `belongs_to user`
* `belongs_to product`




