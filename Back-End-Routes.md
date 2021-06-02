# Back End Routes

## Users

`GET /api/user/:id`
* Returns the information for one user

## Sessions
`GET /api/auth/`
* Returns the informations for the logged in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/login`
* Logs out a user

## Categories
`GET /api/category/`
* Returns all categories

`GET /api/category/:id`
* Returns information associated with one category

## Listings
`GET /api/listings/`
* Returns all listings

`GET /api/listings/:id`
* Returns information associated with one listing

`GET /api/listings/:categoryId`
* Returns listings associated with category id

## Services
`GET /api/services/:userId`
* Returns all services user has created

`POST /api/services/new`
* Creates a new service

`POST /api/services/edit/:id`
* Edits an existing service

`POST /api/services/delete/:id`
* Deletes an existing service

## Reviews 
`GET /api/reviews/`
* Gets all reviews

`GET /api/reviews/:serviceId`
* Gets all reviews associated with a service

`GET /api/reviews/:userId`
* Gets all reviews associated with a user

`POST /api/reviews/add-user/:userId`
* Creates a new review of a user

`POST /api/reviews/add-service/:userId`
* Creates a new review of a service