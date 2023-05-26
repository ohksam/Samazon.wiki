# Backend Routes

## HTML
* `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints
### `users`
* `GET /api/users` - Displays current user's account page
* `POST /api/users` - Register a new account

### `session`
* `GET /api/session` - Sign in
* `POST /api/session` - Restore previous session
* `DELETE /api/session` - Sign out

### `products`
* `GET /api/products` - Returns all product listings (probably home page)
* `GET /api/products/:id` - Returns specific product's info (price, description, reviews, etc.)

### `cart_items`
* `GET /api/users/:id/cart_items` - Returns a specific user's cart (I don't think this is necessary?)
* `POST /api/cart_items` - Add an item to cart
* `PATCH /api/cart_items/:id` - Edit a cart item
* `DELETE /api/cart_items/:id` - Remove an item from cart

### `reviews`
* `POST /api/products/:id/reviews` - Write a review for a product
* `PATCH /api/reviews/:id` - Edit a review (nested routes needed for review actions?)
* `DELETE /api/reviews/:id` - Delete a review