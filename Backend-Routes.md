## Html
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` returns user info of friends/goals/games
* `POST /api/users` sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `friends`
* `POST /api/users/:user_id` - send friend request to :user_id
* `DELETE /api/friends/:user_id` - unfriend :user_id (destroys self from :user_id's friends list as well)
### `games`
* `POST /api/games` - create new game instance
* `PATCH /api/games/:id` - update current game state
* `GET /api/users/:user_id/games` - returns all games of user
* `GET /api/users/user_id/games/:id` - returns game with :id of user
### `goals`
* `GET /api/goals` - returns relevant goals (filtered by data/params)
* `GET /api/goals/:id` - returns goal with :id
* `POST /api/goals` - creates a goal
* `PATCH /api/goals/:id` - edit a goal with :id
* `DELETE /api/goals/:id` - remove a goal with :id