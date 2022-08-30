## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email and preferred password on a clearly laid out form.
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

* As a logged in user, I want to log out via an easy to find log out button under the account section on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the homepage.
      * So that I can easily log out to keep my information secure.


## Dashboard

### Create a new class

* When a new user is created, a new class (with example decks) is automatically created for them.

### Viewing Portfolio

* As a logged-in user, I want to be able to view my portfolio.
  * When I'm on the `/dashboard/` page:
    * I can view the classes I own
    * I can view the latest class I have added to my dashboard and its associated decks

* As a logged in user, I interact with my classes and decks.
  * When I'm on the `/watchlist/:id` page.
      * I can add and delete stocks on that watchlist.


## Classes

### Create a new class

* As a logged in user, I want to be able to create new classes.
  * When I'm on the `/dashboard` page:
    * I can create and submit a new class with a name.
      * So that I can start a new class and start adding decks to the class.

### Viewing classes

* As a logged in user, I want to be able to view my class.
  * When I'm on the `/dashboard/:classId/about` page:
    * I can view the specific class I have created and its "about" information (if provided during class creation).

### Updating classes

* As a logged in user, I want to be able to edit my classes .
  * When I'm on the `/dashboard/:classId/about` or `/dashboard/:classId/decks` page.
      * I can edit a class that I have created using the ellipses next to the class name.

### Deleting watchlist

* As a logged in user, I want to be able to delete my classes .
  * When I'm on the `/dashboard/:classId/about` or `/dashboard/:classId/decks` page.
      * I can delete a class that I have created using the ellipses next to the class name.

## Decks

### Create a new deck

* As a logged in user, I want to be able to create new decks.
  * When I'm on the `/dashboard/:classId/decks` page:
    * I can create and submit a new deck with a name and objective using the "+" icon beneath the class header.
      * So that I can start a new deck and start adding cards to the deck.

### Viewing decks

* As a logged in user, I want to be able to view my decks.
  * When I'm on the `/dashboard/:classId/decks/:deckId/browse` page:
    * I can view the specific deck I have created and the cards within it.

### Updating decks

* As a logged in user, I want to be able to edit my decks.
  * When I'm on the `/dashboard/:classId/decks` page.
      * I can edit a deck that I have created using the ellipses on the deck displayed on the decks page.

### Deleting a deck

* As a logged in user, I want to be able to delete my deck.
  * When I'm on the `/dashboard/:classId/decks` page.
      * I can delete a deck that I have created using the ellipses on the deck displayed on the decks page

## Cards

### Create a new card

* As a logged in user, I want to be able to create new cards for a deck.
  * When I'm on the `/dashboard/:classId/decks/:deckId/cards` page:
    * I can create and submit a new deck with a name and objective using the "+" icon on the right of the page.
      * So that I can add cards to a deck I have created.

### Viewing cards

* As a logged in user, I want to be able to view my cards.
  * When I'm on the `/dashboard/:classId/decks/:deckId/cards` page:
    * I can browse the cards in the deck using the "browse deck" tab.

### Updating cards

* As a logged in user, I want to be able to edit my cards.
  * When I'm on the `/dashboard/:classId/decks/:deckId/cards` page.
      * I can edit a card that I have created using the "edit card" tab.

### Deleting a card

* As a logged in user, I want to be able to delete my cards.
  * When I'm on the `/dashboard/:classId/decks/:deckId/cards` page.
      * I can delete a card that I have created using the "edit card" tab.
