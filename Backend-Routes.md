## HTML 
+ GET / StaticPagesController#root

## API Endpoints
### users
+ GET /api/users - returns user information/profile
+ POST /api/users - sign up

### session
+ POST /api/session - login
+ DELETE /api/session - logout

### listings
+ GET /api/listings - returns relevant listings (filtered by data/params)
+ GET /api/listings/:id - returns a listing

### hostings
+ GET /api/hostings - return all current user's hostings
+ GET /api/hostings/:id - return a hosting
+ POST /api/hostings - creates a hosting
+ POST /api/hostings/:id - edits a hosting
+ DELETE /api/hostings/:id - removes a hosting

### trips
+ GET /api/trips - returns all current user's reservations
+ GET /api/trips/:id - returns a reservation
