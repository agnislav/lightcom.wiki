# API Overview

**Status**: In progress

## Common things

### Response format
#### JSON
`Accept: application/json`

#### XML (planned)
`Accept: application/xml`

### API versions
#### URI-based
`GET /v1/someaction`

`GET /v2/sameaction`

## Structure

### Global
#### Get catalog structure (for navigation)
`GET /v1/categories/{parent category id}`

### Search/Browse subsystem
#### Get product list for category
`GET /v1/products/category/{category id}`

#### Get product list by search
`GET /v1/products/search/{query}`

#### Get search suggestions
`GET /v1/suggestions/{term}`

### Product subsystem
#### Get product information
`GET /v1/product/{pid}`

### Cart subsystem
#### Get cart
`GET /v1/cart`

#### Add or update product to cart
`PUT /v1/cart/product/{id}/{qty}`

#### Remove product from cart
`DELETE /v1/cart/product/{id}`

#### Apply coupon
`PUT /v1/cart/coupon/{id}`

#### Remove coupon
`DELETE /v1/cart/coupon/{id}`

### Checkout subsystem
#### Create order
`POST /v1/order`

### Recommendations subsystem
#### Get recommendations for a product
`GET /v1/recommendations/{type}/product/{id}`

#### Get recommendations for a cart
`GET /v1/recommendations/{type}/cart`

### My Account subsystem
#### Account
##### Create an account
`POST /v1/account/create`

##### Remove an account
`DELETE /v1/account/{id}`

##### Update a profile
`PUT /v1/account/profile`

##### Reset password
`POST /v1/account/reset`

#### Authentication
Isn't clear enough yet.

Read:
- http://stackoverflow.com/questions/319530/restful-authentication
- http://www.berenddeboer.net/rest/authentication.html
- http://broadcast.oreilly.com/2009/12/principles-for-standardized-rest-authentication.html
- http://blog.synopse.info/post/2011/05/24/How-to-implement-RESTful-authentication

##### Sign in
##### Sign out


#### Wishlist
##### Get a wishlist
`GET /v1/wishlist`

##### Add a product to a wishlist
`PUT /v1/wishlist/product/{id}`

##### Remove a product from a wishlist
`DELETE /v1/wishlist/product/{id}`