# Backend routes 

## HTML

* Get / StaticPagesController#root

## API Endpoints

### users

* GET /api/users - returns the user information of products currently for sale or bid. 
* POST /api/users - sign up 

### session

* POST /api/session - log in
* DELETE /api/session - log out

### products 

* GET /api/products - returns relevant products (filtered by data / params)
* GET /api/products/:product_id - returns a product listing 
* POST /api/products - creates a product listing 
* PATCH /api/products/:product_id - edit a product listing 
* DELETE /api/products/:product_id - delete a product listing 

### bids 

* POST /api/products/:product_id/bid - bid on a product 
* DELETE /api/products/:product_id/bid - remove bid on a product 

### reviews 

* POST /api/users/:seller_id - submit a rating and leave a review. 







