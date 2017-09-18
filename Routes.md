## API Endpoints
----
### users
* ```POST /api/users``` sign up 

### restaurants
* ```POST /api/restaurants``` create new restaurant 
* ```GET /api/restaurants/:restaurant_id``` restaurant show page
* ```PATCH /api/restaurants/:restaurant_id``` Edit Restaurant (Open to all like wikipedia)
* ```GET /api/restaurants``` returns list of relevant restaurants 

### reservations
* ```GET /api/reservations/:user_id``` user's reservations (upcoming or history)
* ```POST /api/reservations``` create new rsvp 
* ```DELETE /api/reservations/:user_id``` cancel rsvp

### reviews
* ```POST /api/restaurants/:restaurant_id``` create new review
* ```GET /api/restaurants/:restaurant_id``` show restaurant reviews
* ```GET /api/user/:user_id```show user's reviews

## Frontend Routes
----
* ```/login```
* ```/signup```
* ```/users/:user_id``` - profile page has reservations + reviews list
* ```/search``` - restaurant search index
* ```/restaurant/:restaurant_id``` - restaurant show page
* ```/restaurants/new``` - create restaurant
* ```/restaurant/:restaurant_id/:edit``` - edit restaurant

 