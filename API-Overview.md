# API Overview

**Status**: In progress

## Common things
### Request format
#### URI
##### API version
`GET /v1/someaction`

`GET /v2/sameaction`

#### Headers
##### Applicable response format
`Accept: application/json`

`Accept: application/xml` (some day)

#### Body
Each POST/PUT request contains JSON that describes object to be created/updated. Will be described for each applicable request.

### Response format
TBD. Possibly [JSON-API](http://jsonapi.org) structure will be used

### API versions
#### URI-based
`GET /v1/someaction`

`GET /v2/sameaction`

## Structure

### Global
#### Get catalog structure (for navigation)
`GET /v1/categories/{parent category id}`

### Search/Browse subsystem
#### Get product list by search
`GET /v1/products/search/{query}`

### Product subsystem
#### Get product information
`GET /v1/products/{pid}`

#### Get product list for category
`GET /v1/products/category/{category id}`

### Search subsystem
#### Search for product
`GET /v1/search/products/{query}/offset/{offset}/limit/{limit}`

#### Search for content
`GET /v1/search/content/{query}/offset/{offset}/limit/{limit}`

#### Search everywhere
`GET /v1/search/{all}/{query}/offset/{offset}/limit/{limit}`

#### Get search suggestions
`GET /v1/search/suggestions/{term}/{quantity}`

### Cart/Checkout subsystem
#### Get cart
`GET /v1/cart`

#### Add or update product to cart
`PUT /v1/cart/product/{id}/{quantity}`

Updates number of product items in cart using REPLACE approach. New quantity replaces the existing one. 

#### Remove product from cart
`DELETE /v1/cart/product/{id}`

#### Apply coupon
`PUT /v1/cart/coupon/{id}`

#### Remove coupon
`DELETE /v1/cart/coupon/{id}`

#### Get available shipping methods
`GET /v1/cart/shippingmethods`

#### Choose a shipping methods
`PUT /v1/cart/shippingmethods/{id}`

#### Get available payment methods
`GET /v1/cart/paymentmethods`

#### Get available payment methods
`PUT /v1/cart/paymentmethods/{id}`

### Orders subsystem
#### Create order
`POST /v1/orders`

_Order object format is TBD._

#### Get orders list
`GET /v1/orders`

#### Get order details
`GET /v1/orders/{id}`

#### Cancel order
`DELETE /v1/orders/{id}`

### Recommendations subsystem
#### Get recommendations for a product
`GET /v1/recommendations/{type}/product/{id}`

#### Get recommendations for a cart
`GET /v1/recommendations/{type}/cart`

### My Account subsystem
#### Account
##### Create an account
`POST /v1/accounts`

_Account object format is TBD._

##### Get account details
`GET /v1/accounts/{id}`

##### Remove an account
`DELETE /v1/accounts/{id}`

##### Update an account
`PUT /v1/accounts/{id}` or `PATCH /v1/accounts/{id}`

_Account object format is TBD._

##### Reset password
`POST /v1/accounts/{id}/password/reset`

_Reset password object format is TBD._

##### Update password
`POST /v1/accounts/{id}/password/update`

_Update password object format is TBD._

#### Authentication

##### Sign in
`PUT /v1/accounts/{id}/login`

##### Sign out
`PUT /v1/accounts/{id}/logout`

#### Wishlist
##### Get a wishlist
`GET /v1/wishlists/{id}`

##### Add/Update a product/quantity to a wishlist
`PUT /v1/wishlists/{id}/product/{id}/{quantity}`

Updates number of product items in a wishlist using REPLACE approach. New quantity replaces the existing one. 

##### Remove a product from a wishlist
`DELETE /v1/wishlist/{id}/product/{id}`