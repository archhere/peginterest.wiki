**Frontend Routes** 

*** GENERAL**
 * /login
 * /signup
 * /feed - pins feed, homepage

* USER
 * /users/:userId - user profile
 * /users/:userId - user profile

* PEGS
 * /pegs/new - create a peg
 * /pegs/:pegId - peg show
 * /pegs/:pegId/edit - edit/update a peg

* BOARD

 * /boards/new - create a board
 * /boards/:boardId - board show
 * /boards/:boardId/edit - edit/update a board



* Backend Routes

* USERS
 * GET /api/users - returns the user information for the User Search feature
 * POST /api/users - sign up
 * GET /api/users/:id - returns user information for single user 

* PEGS
 * GET /api/pegs - returns all pegs 
 * GET /api/pegs/:id - returns a peg
 * POST /api/pegs - creates a peg
 * PATCH /api/pegs/:id - edit a peg
 * DELETE /api/pegs/:id - remove a peg

* BOARDS
 * GET /api/boards - returns all boards 
 * GET /api/boards/:id - returns a board
 * POST /api/board - creates a board
 * PATCH /api/boards/:id - edit a board
 * DELETE /api/boards/:id - remove a board


