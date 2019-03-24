# Users

| column name         | data type     | details                     |
| :------------------ |:--------------| :---------------------------|
| `id`                | integer       | not null, primary key       |
| `username`          | string        | not null, indexed, unique   |
| `email`             | string        | not null, indexed, unique   |
| `session_token`     | string        | not null, indexed, unique   |
|`password_digest`    | string        | not null                    |
| `image_url`         | string        | not null                    |
| `gender`            | string        | not null                    |
| `city`              | string        | not null                    |
| `birthday`          | date          | not null                    |
| `about`             | text          | not null                    |
| `favorite_material` | string        | not null                    |
| `created_at`        | timestamp     | not null                    |
| `updated_at`        | timestamp     | not null                    |     

* `username` is indexed and unique
* `email` is indexed and unique
* `session_token` is indexed and unique
* `User` has many `listed products`, `purchases`, `sales`, and `reviews`
* `User` has one `Shopping Cart`



<br/>

# Products

| column name     | data type     | details                      |
| :-------------- |:--------------| :----------------------------|
| `id`            | integer       | not null, primary key        |
| `product_name`  | string        | not null, indexed            |
| `description`   | text          | not null                     |
| `price`         | float         | not null                     |
| `user_id`       | integer       | not null, index, foreign key |

* `product_name` is indexed
* `user_id` is indexed and references the merchant who listed the product
* the relationship between `product_name` and `user_id` is indexed and unique to ensure that a user cannot post the same product multiple times
* each `Product` belongs to a merchant `User`
* each `Product` has many `Product Images`, `Product Categories`, and `Reviews`

<br/>

# Product Images

| column name     | data type     | details                      |
| :-------------- |:--------------| :----------------------------|
| `id`            | integer       | not null, primary key        |
| `product_id`    | integer       | not null, index, foreign key |
| `image_url`     | string        | not null                     |

* joins table for storing many images for one product
* `product_id` is indexed and not unique
* each `Product Image` belongs to a `Product`

<br/>

# Product Categories

| column name     | data type     | details                      |
| :-------------- |:--------------| :----------------------------|
| `id`            | integer       | not null, primary key        |
| `product_id`    | integer       | not null, index, foreign key |
| `category`      | string        | not null                     |

* joins table for storing many categories for one product
* `product_id` is indexed and not unique 
* each `Product Category` belongs to a `Product`

<br/>

# Shopping Carts

| column name     | data type     | details                      |
| :-------------- |:--------------| :----------------------------|
| `id`            | integer       | not null, primary key        |
| `quantity`      | integer       | not null                     |
| `product_id`    | integer       | not null, index, foreign key |
| `user_id`       | integer       | not null, index, foreign key |
| `order_id`      | integer       | nullable, index, foreign key |

* the relationship between `user_id` and `product_id` is indexed and unique
* `user_id` references a shopping User
* `product_id` refers to a Product
* `order_id` references a transaction on the Orders table
* each row pertains to `Product` a `User` has in their `Cart`. Upon checkout, a `User's` rows are appended with an `order_id` 


<br/>

# Orders

| column name     | data type     | details                      |
| :-------------- |:--------------| :----------------------------|
| `id`            | integer       | not null, primary key        |
| `shopper_id`    | integer       | not null, index, foreign key |
| `order_total`   | float         | not null                     |


* `shopper_id` references a shopping `User`
* an `order` belongs to a `shopper`

<br/>

# Reviews

| column name     | data type     | details                      |
| :-------------- |:--------------| :----------------------------|
| `id`            | integer       | not null, primary key        |
| `body`          | text          | not null                     |
| `rating`        | integer       | not null, range (0 - 5)      |
| `product_id`    | integer       | not null, index, foreign key |
| `user_id`       | integer       | not null, index, foreign key |

* the relationship between `user_id` and `product_id` is indexed and unique (a user can review an item only once)
* `user_id` references a shopping User
* `product_id` refers to a Product

