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
+ `GET /api/restaurants/:restaurant_id/reviews` - returns associated reviews for given restaurant
+ `GET /api/reviews/:id` - returns review
+ `POST /api/reviews` - creates a review
+ `PATCH /api/reviews/:id` - edits a review
+ `DELETE /api/reviews/:id` - removes a review

### `menu items`
+ `GET /api/menu_items/:id` - returns menu item

### `restaurants`
+ `GET /api/restaurants` - returns restaurant information
+ `GET /api/restaurants/:restaurant_id/menu_items` - returns associated menu items for given restaurant