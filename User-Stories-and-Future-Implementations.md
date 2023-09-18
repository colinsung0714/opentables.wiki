# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I click the `sign-up' button in user profile button:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I click the `log-in button' in user profile button:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `user-profile-button`:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page.
      * So that I can easily log out to keep my information secure.

## Restaurant

### Create Restaurant

* As a logged in user, I want to be able to create new Restaurant.
  * When I'm on the `/restaurants/new` page:
    * I can upload restaurant picture, and new restaurant with name, phone number, street, city, state, country, description, categories, business hours.

### Update Restaurant

* As a logged in user, I want to able to edit my restaurant by clicking an Update button in user's manage restaurant page.
  * When I'm on the `/user/:userId/restaurants` page:
    * I can edit restaurant informations.

### Delete Restaurant

* As a logged in user, I want to be able to delete my restaurant by clicking an delete in user's manage restaurant page.
  * When I'm on the `/user/:userId/restaurants` page:
    * I can click "Delete" to permanently delete restaurant.

## Reservation

### Create Reservation

* As a logged in user, I want to be able to make new reservation for restaurant.
  * When I click 'Find a Time' on the `/restaurants/:restaurantId` page or '/user/:userId/restaurants/:restaurantId/reservations/new'':
    * I can make reservation with party size, date, time.

### Viewing Reservation

* As a logged in user, I want to view all reservations.
  * When I'm on the `/user/:userId/reservations` page:
    * I can view all reservations.

### Updating Reservation

* As a logged in user, I want to be able to edit my reservation by clicking an Update Reservation button in manage reservation page.
  * When I'm on the `/user/:userId/reservations`:
    * I can click "Modify Reservation" to make changes to reservation information as date, time and party number.

### Deleting Reservation

* As a logged-in user, I would like the option to cancel my reservation by clicking on a 'Cancel Reservation' button on the manage reservation page, or delete a previous reservation by clicking on a 'Delete Reservation' button.
  * When I'm on the `/user/:userId/reservations` page :
    * I can click "Cancel Reservation" to permanently delete an upcoming reservation.
    * I can click "Delete Reservation" to permanently delete an previous reservation.


## Review

### Create A Review

* As a logged in user, I want to be able to post a new review.
  * When I click 'Levave a Review' button on the '/user/:userId/reservation' page:
    * I can upload and post a review.

### Viewing Review

* As a logged in user, I can view my review on the restaurant page.
  * When I'm on the `/restaurants/:restaurantId` page:
    * I can view all comments.

### Update Review

* As a logged in user, I want to be able to update review by clicking a Update button on the '/restaurants/:restaurantId' page or by clicking a Update your Review button on the '/user/:userId/reservations' page.
  * When I'm on the `/restaurants/:restaurantId` page:
    * I can click "Update" to update a review I have posted.
  * When I'm on the `/restaurants/:restaurantId` page:
    * I can click "Update your Review" to update a review I have posted.

### Deleting Review

* As a logged in user, I want to be able to delete review by clicking a Delete button on the 'restaurants/:restaurantId' page.
  * When I'm on the `/restaurants/:restaurantId` page:
    * I can click "Delete" to permanently delete a review I have posted.



## Menu and Menu Items

### Create A Menu and Menu Items

* As a logged in user, I want to be able to add a new menu and Menu items for my restaurant.
  * When I click 'New Menu' button on the '/user/:userId/menus' page:
    * I can upload and post a menu with menu items.

### Viewing Menu

* As a logged in user, I can view my menu and menu items on the restaurant page.
  * When I'm on the `/restaurants/:restaurantId` page:
    * I can view menu item and menu.

### Update Menu

* As a logged in user, I want to be able to update menu and munu items by clicking a Update Menu button on the '/restaurants/:restaurantId' page.
  * When I'm on the `/restaurants/:restaurantId` page:
    * I can click "Update Menu" to update a menu and menu items.

### Deleting Menu and Menu Items

* As a logged in user, I want to be able to Delete Menu by clicking a Delete button on the 'restaurants/:restaurantId' page.
  * When I'm on the `/restaurants/:restaurantId` page:
    * I can click "Delete" to permanently delete a Menu.

* As a logged in user, I want to be able to Delete Menu Items by clicking a Delete Item button on the 'restaurants/:restaurantId/menus' page.
  * When I'm on the `/restaurants/:restaurantId/menus` page:
    * I can click "Delete Item" to permanently delete a Menu.







