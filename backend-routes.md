# Backend Routes
## HTML
* `GET/` `StaticPagesController#root`
## API Endpoints
### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `board`
* `GET /api/boards` - shows all boards in the feed
* `GET /api/boards/:id` - returns a board
* `POST /api/boards` - creates a board
* `PATCH /api/boards/:id` - edit a board information
* `DELETE /api/boards/:id` - removes a board

### `list`
* `GET /api/lists` - shows all lists in the board
* `POST /api/lists/` - creates a list in the board
* `PATCH /api/lists/:id` - edit a list information
* `DELETE /api/lists/:id` - removes a list 

### `card`
* `POST api/cards/` - creates a card in a list
* `PATCH api/cards/:id` - edit a card information
* `DELETE /api/cards/:id` - removes a card

### `comment`
* `POST api/comments` - creates a comment in a card
* `PATCH api/comments/:id` - edit a comment
* `DELETE api/comments/:id` - removes a comment

