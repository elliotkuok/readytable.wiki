# Backend Routes

## HTML
- `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints
### `users`
- `GET /api/users/:id` - Retrieves user information, current reservations, places they've dined
- `POST /api/users` - User sign up

### `session`
- `GET /api/session` - restore session
- `POST /api/session` - log in
- `DELETE /api/session` - log out
