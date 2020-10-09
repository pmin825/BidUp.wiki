# Backend routes 

## HTML

* `Get / StaticPagesController#root`

## API Endpoints

### `users`

* GET `/api/users/` - retrieves all users for the search feature to look for user
* GET `/api/users/:id` - returns the user information of products currently for sale or bid. 
* POST `/api/users` - sign up 

### `session`

* POST `/api/session` - log in
* DELETE `/api/session` - log out

### `products `

* GET `/api/products` - for the product search feature
* GET `/api/products/:id` - returns a product listing 
* POST `/api/products` - creates a product listing 
* PATCH `/api/products/:id` - edit a product listing 
* DELETE `/api/products/:id` - delete a product listing 

### `bids `

* POST `/api/products/:product_id/bids` - bid on a product 
* DELETE `/api/products/:product_id/bids` - remove bid on a product 

### `reviews `

* POST `/api/users/:seller_id/reviews` - submit a rating and leave a review







