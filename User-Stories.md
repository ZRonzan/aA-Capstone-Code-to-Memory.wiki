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

* As a logged-in user, I want to be able to view my dashboard.
  * When I'm on the `/dashboard/` page:
    * I can view the classes I own
    * I can view the latest class I have added to my dashboard and its associated decks.


## Classes

### Create a new class

* As a logged in user, I want to be able to create new classes.
  * When I'm on the `/dashboard` page:
    * I can create and submit a new class with a name.
      * So that I can start a new class and start adding decks to the class.

### Viewing classes

* As a logged in user, I want to be able to view my class.
  * When I'm on the `/dashboard/:classId/about` page:
    * I can view the specific class I have created and its "about" information.

### Updating classes

* As a logged in user, I want to be able to edit my classes .
  * When I'm on the `/dashboard/:classId/about` or `/dashboard/:classId/decks` page.
      * I can edit a class that I have created using the ellipses next to the class name.
      * I can edit the about details using the edit button on the /about page for that class

### Deleting class

* As a logged in user, I want to be able to delete my classes .
  * When I'm on the `/dashboard` page.
      * I can delete a class that I have created using the delete icon next to the class card.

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
  * When I'm on the `/dashboard/:classId/decks/:deckId/preview` page:
    * I can create and submit a new deck with a name and objective using the "+" icon on the right of the page.
      * So that I can add cards to a deck I have created.

### Viewing cards

* As a logged in user, I want to be able to view my cards.
  * When I'm on the `/dashboard/:classId/decks/:deckId/browse` or `/dashboard/:classId/decks/:deckId/preview` page:
    * I can browse the cards in the deck using the "browse/study" or "preview" tabs.

### Updating cards

* As a logged in user, I want to be able to edit my cards.
  * When I'm on the `/dashboard/:classId/decks/:deckId/preview` page.
      * I can edit a card that I have created using the "edit card" icon next to a card preview.

### Deleting a card

* As a logged in user, I want to be able to delete my cards.
  * When I'm on the `/dashboard/:classId/decks/:deckId/preview` page.
      * I can delete a card that I have created using the "edit card" icon next to a card preview.

## Study/mastery score

### Create a new mastery score for a card

* As a logged in user, I want to be able to create a new mastery score for a card I have viewed.
  * When I'm on the `/dashboard/:classId/decks/:deckId/browse` page:
    * I can create a new mastery record by clicking on a rating after revealing the answer to a card (if a rating has not been given to the card 
      previously (border color is grey)

### Viewing mastery scores

* As a logged in user, I want to be able to view my mastery scores for cards in a deck.
  * When I'm on the `/dashboard/:classId/decks/:deckId/browse` or `/dashboard/:classId/decks/:deckId/preview` page:
    * I can browse the cards in the deck and see a color underneath corresponding to the rating i have given it previously.
        * 1 - Purple
        * 2 - Orange
        * 3 - Yellow
        * 4 - Green
        * 5 - Blue
        * No rating given yet - Grey

### Updating mastery score for a card

* As a logged in user, I want to be able to change my mastery score for a card.
  * When I'm on the `/dashboard/:classId/decks/:deckId/browse` page.
      * I can edit the mastery score for a card by clicking on a different rating if a previous rating already exists (i.e. a border color has been 
        assigned).

### Deleting mastery scores

* As a logged in user, I want to be able to delete mastery scores for a deck or class.
  * When I'm on the `/dashboard/:classId/decks` or `/dashboard/:classId/decks/:deckId/browse` pages.
      * I can reset (by deleting associated mastery records) my mastery progress by clicking the reset progress buttons when viewing a class or specific 
        deck
