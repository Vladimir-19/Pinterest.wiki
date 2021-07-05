# API Endpoints

***

# users
  * GET /api/users/:userId - return user information with user's boards/pins
  * POST /api/users - sign up user
  * PATCH /api/users/:userId - edit user info

# session
  * POST /api/session - log in user
  * DELETE /api/session - log out user

# boards
  * GET /api/boards/:boardId - return a board
  * POST /api/boards - create new board
  * PATCH /api/boards/:boardId - edit a board
  * DELETE /api/boards/:boardId - delete a board

# pins
  * GET /api/pins - return relevant pins (filtered by params)
  * GET /api/pins/:pinId - return a pin
  * POST /api/pins - create new pin
  * PATCH /api/pins/:pinId - edit a pin
  * DELETE /api/pins/:pinId - delete a pin
