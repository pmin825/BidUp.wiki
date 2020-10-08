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

GET /api/products - returns relevant products (filtered by data / params)
GET /api/products/:id - returns a product listing 
POST /api/products - creates a product listing 
PATCH /api/products/:id - edit a product listing 
DELETE /api/products/:id - delete a product listing 

 






