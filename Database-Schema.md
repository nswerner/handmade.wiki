# Users

| column name         | data type     | details                     |
| :------------------ |:--------------| :---------------------------|
| `id`                | integer       | not null, primary key       |
| `username`          | string        | not null, indexed, unique   |
| `email`             | string        | not null, indexed, unique   |
| `session_token`     | string        | not null, indexed, unique   |
| `password_digest`   | string        | not null                    |
| `cart_id`           | string        | not null, indexed, unique   |
| `image_url`         | string        | not null                    |
| `gender`            | string        |                             |
| `city`              | string        |                             |
| `birthday`          | date          |                             |
| `about`             | text          |                             |
| `favorite_material` | string        |                             |
| `created_at`        | timestamp     | not null                    |
| `updated_at`        | timestamp     | not null                    |     

* `username` is indexed and unique
* `email` is indexed and unique
* `session_token` is indexed and unique
* `cart_id` references a `User's` current `Shopping Cart`
* `User` has many `listed products`, `purchases`, `sales`, and `reviews`
* `User` belongs to a `Shopping Cart`

<br/>

# Products

| column name     | data type     | details                      |
| :-------------- |:--------------| :----------------------------|
| `id`            | integer       | not null, primary key        |
| `product_name`  | string        | not null, indexed            |
| `description`   | text          | not null                     |
| `price`         | float         | not null                     |
| `user_id`       | integer       | not null, index, foreign key |
| `created_at`    | timestamp     | not null                     |
| `updated_at`    | timestamp     | not null                     |

* `product_name` is indexed
* `user_id` is indexed and references the merchant who listed the product
* The relationship between `product_name` and `user_id` is indexed and unique to ensure that a user cannot post the same product multiple times
* Each `Product` belongs to a merchant `User`
* Each `Product` has many `product_images`, `product_reviews`
* BONUS: Each `Product` has many `product_categories`

<br/>

# Product Images

| column name     | data type     | details                      |
| :-------------- |:--------------| :----------------------------|
| `id`            | integer       | not null, primary key        |
| `product_id`    | integer       | not null, index, foreign key |
| `image_url`     | string        | not null                     |
| `created_at`    | timestamp     | not null                     |
| `updated_at`    | timestamp     | not null                     |

* joins table storing many images for one product
* `product_id` is indexed and not unique
* Each `Product Image` belongs to a `Product`

<br/>

# Shopping Carts

| column name     | data type     | details                      |
| :-------------- |:--------------| :----------------------------|
| `id`            | integer       | not null, primary key        |
| `user_id`       | integer       | not null, index, foreign key |
| `created_at`    | timestamp     | not null                     |
| `updated_at`    | timestamp     | not null                     |

* `user_id` references a shopping `User`
* A `Shopping Cart` belongs to a `User` and has many `Shopping Cart Items`

<br/>

# Shopping Cart Items

| column name     | data type     | details                      |
| :-------------- |:--------------| :----------------------------|
| `id`            | integer       | not null, primary key        |
| `quantity`      | integer       | not null                     |
| `product_id`    | integer       | not null, index, foreign key |
| `cart_id`       | integer       | not null, index, foreign key |
| `created_at`    | timestamp     | not null                     |
| `updated_at`    | timestamp     | not null                     |


* the relationship between `cart_id` and `product_id` is indexed and unique
* `user_id` references a shopping `User`
* `product_id` refers to a `Product`
* `order_id` references a transaction on the Orders table
* each `Shopping Cart Item` belongs to a `Product` that a `User` has in their `Shopping Cart`. 

<br/>

# Orders

| column name        | data type     | details                              |
| :----------------- |:--------------| :------------------------------------|
| `id`               | integer       | not null, primary key                |
| `cart_id`          | integer       | not null, index, foreign key, unique |
| `order_total`      | float         | not null                             |
| `billing_address`  | string        | not null                             |
| `billing_city`     | string        | not null                             |
| `billing_state`    | string        | not null                             |
| `billing_zip`      | string        | not null                             |
| `shipping_address` | string        | not null                             |
| `shipping_city`    | string        | not null                             |
| `shipping_state`   | string        | not null                             |
| `shipping_zip`     | string        | not null                             |
| `email_address`    | string        | not null                             |
| `telephone_number` | string        | not null                             |
| `fulfilled`        | boolean       | not null                             |
| `created_at`       | timestamp     | not null                             |
| `updated_at`       | timestamp     | not null                             |

* Each `Order` belongs to a `Shopping Cart`, which holds references to many `Shopping Cart Items`
* Each `Order` takes a 'snapshot' of the `User` at the time of checkout. This will provide a record of the `User's` details at the time of purchase which otherwise would have been lost if the `User` changed their details

<br/>

# Reviews

| column name     | data type     | details                      |
| :-------------- |:--------------| :----------------------------|
| `id`            | integer       | not null, primary key        |
| `body`          | text          | not null                     |
| `rating`        | integer       | not null, range (0 - 5)      |
| `product_id`    | integer       | not null, index, foreign key |
| `user_id`       | integer       | not null, index, foreign key |
| `created_at`    | timestamp     | not null                     |
| `updated_at`    | timestamp     | not null                     |

* the relationship between `user_id` and `product_id` is indexed and unique (a user can review an item only once)
* Each `Review` belongs to the `User` who purchased it
* Each `Review` belongs to a product

<br/>

# BONUS: Product Categories

| column name     | data type     | details                      |
| :-------------- |:--------------| :----------------------------|
| `id`            | integer       | not null, primary key        |
| `product_id`    | integer       | not null, index, foreign key |
| `category`      | string        | not null                     |
| `created_at`    | timestamp     | not null                     |
| `updated_at`    | timestamp     | not null                     |

* joins table for storing many categories for one product
* `product_id` is indexed and not unique 
* each `Product Category` belongs to a `Product`

<br/>

