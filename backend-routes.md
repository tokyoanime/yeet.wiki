# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user profile page
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `businesses`
+ `GET /api/businesses/:id` - returns business page
+ `POST /api/businesses` - creates a business page
+ `PATCH /api/businesses/:id` - edit a business page


### `review`
+ `POST /api/businesses/:business_id/review` - creates a new review
+ `PATCH /api/businesses/:business_id/review` - edit/update a review
