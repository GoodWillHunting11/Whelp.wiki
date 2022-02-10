# User Stories


### Sign up
- As an unregistered user, I want to be able to sign up for a website via the sign up link
	- When I'm on that sign up page, I would like to add my username, email, and password
		* I would like the website to log me in upon a successful completion. 
            * When I enter invalid information in the signup form, I would like the website to inform me of the validations I failed to pass 
            

### Login

 - As a registered user, I would like to be able to login via the login form.
	 - When I'm on the login page
        * I would like to enter my username and password
            * I would like the website to log me in
- As a registered user using invalid data
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with valid entries except my password

### Demo User (admin)
 * As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest awithout signing up or logging in
    * When I'm on either the /signup or /login pages
        - I can click on a Demo User button to log me in and allow me access as an admin user to give me access to all CRUD functions
           * So that I can test the site's features and functionality without needing to stop and enter credentials

### Log Out
     
 * As a logged in user, I want to log out via an easy to find log out button on the navigation bar
	 * While on any page of the site
		 * I can log out of my account and be redirected to the splash page for unautehtnicated users
			 * So that I can easily log out to keep my information secure

# whelp!

### User Home Page

 - As a logged in user, I would like to have a navigation bar
     * So that I can navigate to a page to write a review for a new business listing or
     * Write a review for an existing business listing found either through the search bar or by using categorical filters

- As a logged in user, I would like to have a search bar
    * So that I can search for businesses and read their reviews and ratings

- As a logged in user, I want to be able to suggested businesses near me
    * So that I can see their reviews and ratings in the event that I am in need of their services

### Business Listing (CRUD)

- As a logged in user, I would like to be able to create a new business listing if it does not exist 
     * So that I can add my rating, review, and photos to that business
     * And enable others to do the same

- As a logged in user, I would like be directed to the businesses that I have added
    * So that I can read and edit my review, as well as reading reviews and ratings left by other members

- As a logged in "admin" user, I want to be able to edit a business listing 
    * So that the listing displays accurate information in the event a user enters inaccurate information

- As a logged in "admin" user, I want to be able to delete a business listing 

### Ratings and Reviews (CRUD)

- As a logged out user, I want to be able to access a list of reviews/ratings on a business listing page
    * So that I can see what other people think about a given business

- As a logged in user, I would like be able to leave my own reviews/ratings for a particular business listing
    * So that I can share my thoughts about a particular business with other users

- As a logged in user, I would like be able to edit the reviews/ratings I've left
    * So I can fix typos I may have accidentally left in a review/rating
    * And so that I can alter a review/rating in the event that my thoughts toward a business change

- As a logged in user, I would like be able to delete the reviews/ratings I've left
    * So that I can remove my thoughts on a particular business from public view

### Maps (Partial CRUD)
- As a logged in user, I would like a map to display the location of a business listing
    * So that I can see if that is somewhere I'm willing to travel if I'm in need of their services

- As a logged in "admin" user, I want to be able to edit the location of a specific business listing
    * So that the location remains accurate in the event that the business listing moves locations or a user enters inaccurate information

### Search and Filters (Partial CRUD)
- As a logged in user, I would like to search a business listing by name via the search bar
    * So that I can find a business that provides the services that I need

- As a logged in user, I would like to filter the business listings by category
    * So that I can see a list of business that match the type of service that I need