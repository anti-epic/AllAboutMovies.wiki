# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Reviews

### Create Review

* As a logged in user, I want to be able to post new review.
  * When I'm on the `/movie/:movieId` page:
    * I can write and submit a new review.
      * So that I can share my thoughts about the movie with other viewers.

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent reviews to any movie I clicked on.
  * When I'm on any movie page (not the home page) `/movie/:movieId` page:
    * I can view the most recent review or click on a button titled "read all reviews" to see the 10 per page.
      * So that I can read other reviews from the same movie.

### Updating Review

* As a logged in user, I want to be able to edit my review by clicking an Edit button associated with the review on the specific movies main page.
  * When I'm on the `/movie/:movieId` page:
    * I can click "Edit" to make permanent changes to review I have posted.
      * So that I can fix any errors I make in my review.

### Deleting Review

* As a logged in user, I want to be able to delete my review by clicking a Delete button associated with the review anywhere that review appears.
  * When I'm on the `/movie/:movieId` pages:
    * I can click "Delete" to permanently delete a  review I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.



## Watchlist

### Create(add) to Watchlist

* As a logged in user, I want to be able add movies to my watchlist
  * When I'm on the `/movie/:movieId` page:
    * I can click a icon to add whichever movie im currently looking at to my watchlist
      * So that I can keep a collection of what to watch next.

### Viewing Watchlist

* As a logged in user, I want to be able to view my selection of movies I have previously added to my personal watchlist
  * When I'm on my watchlist `/watchlist` page:
    * I can view all the movies I have clicked to be added to my watchlist from newest to oldest.
    


### Deleting Watchlist

* As a logged in user, I want to be able to delete each movie from the watchlist.
  * When I'm on the `/watchlist` page:
    * I can click "Delete" to permanently delete a movie from the watchlist.
      * So that when I decide I don't want to watch a movie, or I have just finished watching it; I can delete them from the watchlist.

