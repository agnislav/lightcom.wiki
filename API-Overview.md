# API Overview

## Common things

### Response format
#### JSON
`Accept: application/json`

#### XML (planned)
`Accept: application/xml`

### API versions (2 discuss)
#### URI-based
`GET /v1/someaction`

`GET /v2/anotheraction`

#### Header-based
`Accept: application/ecapi1+json`

`Accept: application/ecapi2+xml`

## Structure

### Global
#### Get catalog structure (for navigation)
`GET /catalog`

### Search/Browse subsystem
#### Get product list for category/search
`GET /products`

#### Get metadata for category/search (refinements, sorting etc)
`GET /products/meta`

#### Get static content for category/search
`GET /products/content`

#### Get search suggestions
`GET /products/suggest/{term}`

### Product subsystem
#### Get product information
`GET /product/{pid}/{qty}`

### Cart subsystem
#### Get cart
`GET /cart`

#### Add product to cart
`PUT /cart/product/{id}/{qty}`

#### Update product in cart
`PUT /cart/product/{id}/{qty}`

#### Remove product from cart
`DELETE /cart/product/{id}`

#### Apply coupon
`PUT /cart/coupon/{id}`

#### Remove coupon
`DELETE /cart/coupon/{id}`

### Checkout subsystem
#### Create order
`POST /order`

### Recommendations subsystem
#### Get recommendations for a product
`GET /recommendations/product/{id}`

#### Get recommendations for a cart
`GET /recommendations/cart`

### My Account subsystem
#### Account
##### Create an account
`POST /account/create`

##### Remove an account
`DELETE /account/{id}`

##### Update a profile
`PUT /account/profile`

##### Reset password
`POST /account/reset`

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
`GET /wishlist`

##### Add a product to a wishlist
`PUT /wishlist/{id}`

##### Remove a product from a wishlist
`DELETE /wishlist/{id}`