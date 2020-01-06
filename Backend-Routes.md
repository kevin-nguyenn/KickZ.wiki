# Backend Routes

## HTML
* `GET/ StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id`
  * Shows a users profile page
* `POST /api/users`
  * Sign Up
* `PATCH /api/users/:id`
### `session`
* `POST /api/session`
  * Sign In
* `DELETE /api/session/:id`
  * Sign Out
### `items`
* `GET /api/items`
  * Shows all relevant items 
* `GET /api/items/:id`
  * Shows a items page
* `POST /api/items/:id`
  * Creates an item
* `PATCH /api/items/:id`
  * Updates an item
* `DELETE /api/items/:id`
  * Removes an item