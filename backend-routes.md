# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the user profile page
+ `POST /api/users` - sign up
+ `PATCH /api/users/:id` - edit user profile

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `businesses`
+ `GET /api/businesses/:id` - returns business page
+ `POST /api/businesses` - creates a business page
+ `PATCH /api/businesses/:id` - edit a business page

### `review`
+ `GET /api/reviews/:business_id` - get all reviews for a business
+ `POST /api/reviews/:business_id` - creates a new review
+ `EDIT /api/reviews/:business_id/edit` - edit/update a review
+ `DELETE /api/reviews/:review_id` - delete a review
