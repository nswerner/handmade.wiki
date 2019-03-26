## Front End Routing
Our components are organized as follows:

__Root__
* App
  * NavBar
    - Search Component
    - Profile Components
  * (main component goes here)
  * Footer
    - Link-Nav Component
    - Policy Component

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





