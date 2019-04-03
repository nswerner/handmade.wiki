# HTML
* `GET /` - StaticPagesController#root
# API Endpoints
## users
* `GET /api/users/:id` - returns the users information including: profile information, orders, sales, listed products, and reviews
* `POST /api/users` - sign up
## session
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## products
* `GET /api/products` - returns relevant products (filtered by data/params)
* `GET /api/products/:id` - returns product
* `POST /api/products` - creates a product
* `PATCH /api/products/:id` - edit a product
* `DELETE /api/products/:id` - remove a product
## shopping cart
* `GET /api/carts/:id` - show a shopping cart
## shopping cart items
* `POST /api/carts/:id/items/` - add a product to a shopping cart
* `UPDATE /api/carts/:cartId/items/:id` - update a shopping cart item's quantity
* `DELETE /api/carts/:cartId/items/:id` - remove an item from the shopping cart
## orders
* `GET /api/users/:userId/orders/` - index of a user's orders
* `GET /api/users/:userId/orders/:id` - returns a particular order
* `POST /api/users/:userId/orders/` - place an order
## reviews
* `POST /api/products/:id/reviews` - creates a product review
* `PATCH /api/products/:productId/reviews/:id` - edit a product review


<br/>
Note: reviews does not include a GET route because it will be rendered via the api/products/show.json.jbuilder view.