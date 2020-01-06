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
### `shoes`
* `GET /api/shoes`
  * Shows all relevant shoes 
* `GET /api/shoes/:ticker`
  * Shows a shoes page
* `GET /api/shoes/search`
  * Shows shoes of search result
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
  * Shows all shoes on user's watchlist
* `POST /api/watchlists`
  * Adds a shoe to watchlist
* `DELETE /api/watchlists/:id`
  * Removes a shoe from watchlist