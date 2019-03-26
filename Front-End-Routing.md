## Front End Routing
Our components are organized as follows:

__Root__
* App
  * NavBar
    - Search Component
    - Profile Components
    - BONUS: Categories
  * (main component goes here)
  * Footer
    - Link-Nav Component
    - Policy Component

<br/>

The following routes, defined in App, will render components between NavBar and Footer.

* / BONUS: (when not logged in)
  * Splash
    * HeroBanner
    * SiteInfo
    * SplashProductIndex
       * SplashProductIndexItems
    * WhatIsHandMade
* / (when logged in)
  * `ProductIndex`
    *`ProductIndexItem`
* /users/:id
  * `UserProfile`
    * `UserPicture`
    * `UserInfo`
* /users/:id/purchases (protected route)
  * `UserOrdersIndex`
    * `UserOrdersIndexItem`
       * `Review`
* /users/:id/sales (protected route)
  * `MerchantSalesIndex`
    * `MerchantSalesIndexItem`
      * `Review`
* /myCart
  * `UserCart`
    * `CartProductsIndex`
      * `CartProductsIndexItem`
* /products
  * `ProductIndex` - all by default, or filtered by search
    * `ProductIndexItems`
* /products/:productId
  * `ProductShow`
    * `ProductPictureIndex`
      * `ProductPictureShow`
      * `ProductPictureIndexItem`
    * `ProductBuyBox`
    * `ProductDescription`
    * `ProductMerchant` - BONUS
    * `ProductReviewsIndex`
      * `ProductReviewIndexItems`
* /products/new
  * NewProduct
    * `UploadImage`
    * `ProductForm`
* /products/:productId/edit
  * `EditProduct`
    * `UploadImage`
    * `ProductForm`








