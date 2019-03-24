# HTML
* `GET /` `StaticPagesController#root`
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
* `PATCH /api/carts/:id` - update a shopping cart
## orders
* `POST /api/orders/` - place an order
## reviews
* `POST /api/products/:id/reviews` - creates a product review
* `PATCH /api/products/:id/reviews/:reviewId` - edit a product review


<br/>
Note: reviews does not include a GET route because it will be rendered via the api/products/show.json.jbuilder view.