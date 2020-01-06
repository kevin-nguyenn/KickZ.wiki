# Backend Routes

## HTML
* `GET/ StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id`
  * Shows a users profile page
* `POST /api/users`
  * Sign Up
### `session`
* `POST /api/session`
  * Sign In
* `DELETE /api/session/:id`
  * Sign Out
### `items`
* `GET /api/items`
  * Shows all relevant items 
* `GET /api/items/:ticker`
  * Shows a items page
### `transactions`
* `GET /api/transaction`
  * Shows all current user's transactions
* `GET /api/transactions/:id`
  * Shows a specific transaction page
* `POST /api/transactions`
  * Adds a transaction
* `PATCH /api/tranactions/:id`
  * Edits a transaction
* `DELETE /api/tranactions/:id`
  * Removes a transaction
### `watchlist`
* `GET /api/watchlists`
  * Shows all items on user's watchlist
* `POST /api/watchlists`
  * Adds item to watchlist
* `DELETE /api/watchlists/:id`
  * Removes item from watchlist