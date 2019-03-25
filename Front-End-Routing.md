## Front End Routing
Our components are organized as follows:

* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

<br/>

The following routes, defined in App, will render components between NavBar and Footer.

* /
  * `Feed`
* /login
  * `SessionForm`
* /signup
  * `SessionForm`
* /users/:userId
  * `UserProfile`
  * /users/:userId/reviews
    * `UserReviews`
  * /users/:userId/orders
    * `UserOrders`
  * /users/:userId/sales
    * `UserSales`
  * /users/:userId/cart
    * `UserCart`
* /products
  * `ProductIndex`
* /products/:productId
  * `ProductIndexItem`
* /products/new
  * `ProductForm`
* /products/:productId/edit
  * `ProductForm`
  * /products/:productId/reviews
    * `ReviewsIndex`





