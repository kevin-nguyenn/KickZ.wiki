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