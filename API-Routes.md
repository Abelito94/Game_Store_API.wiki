# API ROUTES

Please note that all routes in this API should be called with the `/api` prefix before the endpoint:
```
POST http://localhost:3000/api/auth/signup
```

### AUTHENTICATION ENDPOINTS
METHOD | URL                | What does it do
-------|--------------------|---------------------------------
POST   | `auth/signup`      | Create a new account
POST   | `auth/login`       | Authenticates a user

### USERS
METHOD | URL              | AUTH      | What does it do
-------|------------------|-----------|---------------------------------
GET    | `users/:userId`  | yes       | Get One user
PUT    | `users/:userId`  | yes       | Update user
DELETE | `users/:userId`  | yes       | Delete user

### GAME
METHOD | URL              | AUTH  | What does it do
-------|------------------|-------| --------------------------
GET    | `games`          | yes   | Search for game by params
GET    | `games/:gameId`  | yes   | Get One game
POST   | `games`          | yes   | Create a game

### TRANSACTION_RECORD
METHOD | URL              | AUTH  | What does it do
-------|------------------|-------| --------------------------
GET    | `transactions`   | yes   | View all my transactions
GET    | `transactions/:transactionId`   | yes   | View all One transaction
POST   | `transactions`   | yes   | Create a transaction