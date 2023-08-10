# Backend Routes

## HTML
- `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints
### `users`
- `GET /api/users/:id` - retrieves user information, current reservations, places they've dined
- `POST /api/users` - user sign up

### `session`
- `GET /api/session` - restore session
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `restaurants`
- `GET /api/restaurants` - returns all restaurants (then filtered by search parameters)
- `GET /api/restaurants/:id` - returns info of a restaurant with matching id

### `reservations` //can we talk about this and the reviews routes? I feel like I don't have a good grasp on what's going on
- `GET /api/reservations/:id` - returns info of a given reservation
- `POST /api/reservations/reserve` - creates a reservation
- `PATCH /api/reservations/:id` - edits a reservation
- `DELETE /api/reservations/:id` - deletes a reservation

### `reviews`
- `POST /api/reviews` - create a review
- `DELETE /api/reviews/:id` - delete a review
- `PATCH /api/reviews/:id` - edit a review

