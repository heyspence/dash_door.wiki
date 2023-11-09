## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information
+ `POST /api/users` - signs up

### `session`
+ `GET /api/session` - restores session
+ `POST /api/session` - logs in
+ `DELETE /api/session` - logs out

### `reviews`
+ `GET /api/reviews` - returns relevant reviews (filtered by `data`/`params`)
+ `GET /api/reviews/:id` - returns review
+ `POST /api/reviews` - creates a review
+ `PATCH /api/reviews/:id` - edits a review
+ `DELETE /api/reviews/:id` - removes a review

### `menu items`
+ `GET /api/menu_items` - returns relevant menuItems (filtered by `data`/`params`)
+ `GET /api/menu_items/:id` - returns menu item

### `restaurants`
+ `GET /api/restaurants` - returns restaurant information
+ `GET /api/restaurants/:id/menu_item` - returns associated menu items for given restaurant