# Routes

## HTML

 * `GET / StaticPagesController#root`

**Frontend Routes** 

### General
 * `/login`
 * `/signup`
 * `/feed` - pins feed, homepage

### User
 * `/users/:userId` - user profile
 * `/users/:userId` - user profile

### Pegs
 * `/pegs/new` - create a peg
 * `/pegs/:pegId` - peg show
 * `/pegs/:pegId/edit` - edit/update a peg

### Board

 * `/boards/new` - create a board
 * `/boards/:boardId` - board show
 * `/boards/:boardId/edit` - edit/update a board

## BACKEND ROUTES

### users
 * `GET /api/users` - returns the user information for the User Search feature
 * `POST /api/users` - sign up
 * `GET /api/users/:id` - returns user information for single user 

### pegs
 * `GET /api/pegs` - returns all pegs 
 * `GET /api/pegs/:id` - returns a peg
 * `POST /api/pegs` - creates a peg
 * `PATCH /api/pegs/:id` - edit a peg
 * `DELETE /api/pegs/:id` - remove a peg

### boards
 * `GET /api/boards` - returns all boards 
 * `GET /api/boards/:id` - returns a board
 * `POST /api/board` - creates a board
 * `PATCH /api/boards/:id` - edit a board
 * `DELETE /api/boards/:id` - remove a board

### follows
* `POST /api/follows` - creates a followee
* `GET /api/follows/:id` - returns a followee
* `GET /api/follows` - returns all the followees
* `DELETE /api/follows/:id` - removes a followee


