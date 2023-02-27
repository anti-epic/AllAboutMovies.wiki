
![dbschema](https://user-images.githubusercontent.com/110782272/221713987-ed9c6f38-76f5-4f9a-a095-a2faaea18093.png)


# Backend Routes

## Users
### GET /api/users/

* Returns the information for all users
### GET /api/users/:id

* Returns the information for one user
## Sessions
### GET /api/auth/

* Returns the information for the logged in user
### POST /api/auth/signup

* Signs a new user up
### POST /api/auth/login

* Logs in a user
### DELETE /api/auth/

* Logs out a user
## Reviews
### GET /api/:movieId/reviews

* Returns the reviews for the specific movie
### POST /api/:movieId/reviews

* Creates a new review for the specific movie
### PUT /api/reviews/:reviewId

* Updates the users review for the specific movie
### DELETE /api/reviews/:reviewId

* Deletes a single review
## Watchlist
### GET /api/watchlist

* Returns the watchlist for the current user logged in
### POST /api/watchlist

* Creates(adds) a movie to the current users watchlist
### DELETE /api/watchlist/:watchlistId

* Deletes a movie from the watchlist
## Likes
### GET /api/:movieId/likes

* Returns if the logged in user has liked the movie
### POST /api/:movieId/likes

* Creates(adds) a like to the movie
### DELETE /api/:movieId/likes

* Deletes the like from the user for the current movie
## Ratings
### GET /api/:movieId/ratings

* Returns the rating average for the current movie being viewed
### POST /api/:movieId/ratings

* Creates(adds) a rating for the movie
### PUT /api/:movieId/ratings/:reviewId

* Updates the rating for the current movie being viewed