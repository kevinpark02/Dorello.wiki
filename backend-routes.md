# Backend Routes
## HTML
* `GET/` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns the user information of boards, lists, and cards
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
* `GET /api/boards/:board_id/lists` - shows all lists in a board
* `GET /api/boards/:board_id/lists/:id` - returns a list in a board
* `POST /api/boards/:board_id/lists` - creates a list in the board
* `PATCH /api/lists/:id` - edit a list information
* `DELETE /api/lists/:id` - removes a list 

### `card`
* `GET api/lists/:list_id/cards` - shows all cards in a list
* `GET api/lists/:list_id/card/:id` - returns a card in a list
* `POST api/lists/:list_id/cards` - creates a card in a list
* `PATCH api/cards/:id` - edit a card information
* `DELETE /api/cards/:id` - removes a card

### `comment`
* `GET api/cards/:card_id/comments` - shows all comments in a card
* `POST api/cards/:card_id/comments` - creates a comment in a card
* `PATCH api/comments/:id` - edit a comment
* `DELETE api/comments/:id` - removes a comment

