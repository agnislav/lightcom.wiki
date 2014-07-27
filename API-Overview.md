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
#### Get metadata for category/search (refinements, sorting etc)
#### Get static content for category/search
#### Get search suggestions

### Product subsystem
#### Get product information
#### Get product recommendations
#### Add to wishlist

### Cart subsystem
#### Get cart
#### Add product to cart
#### Update product in cart
#### Remove product from cart
#### Apply coupon
#### Remove coupon

### Checkout subsystem
#### Create order

### My Account subsystem
#### Create an account
#### Sign in to account
#### Sign out
#### Update profile
#### Reset password
#### Get a wishlist