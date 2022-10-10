## HTML
* GET / StaticPagesController#root

## Users
* GET /api/users -returns user's information for displayed listing
* GET /api/users/:user_id -delete a user
* POST /api/users -sign up

## Listings
* GET /api/listings -returns listings
* GET /api/listings/:id -returns a listing


## Session
* POST /api/session -login
* DELETE /api/session -logout

## Reviews
* GET /api/reviews -returns reviews for a listing
* GET /api/reviews/:id -returns a review of a listing
* POST /api/reviews -creates a review
* PUT /api/reviews/:id -edit a review
* DELETE /api/reviews/:id -delete a review

## Reservations
* GET /api/reservations -returns reservations of a user
* GET /api/reservations/:id -returns a reservation
* DELETE /api/reservations/:id -deletes a reservation


