# Features List – Code-to-Memory (Brainscape clone)

Below is a list of features included within this application:

## User Authentication
-	New users can create an account with a first name, last name, email and password. Any invalid forms of data will be communicated to the user as validation errors.
-	A demo user button on the main splash page is provided, which logs in with a preloaded demo user.
-	Existing users can log in with their account and start creating and editing their own classes, decks and cards, as well as view their classes, decks and cards
-	only logged in users can create their own classes/decks/cards, edit classes/decks/cards that they have created, and delete classes/decks/cards that they have created.
-	Users can logout using the dropdown on their account link in the navbar.

## Dashboard
-	Upon login, users will be presented with their main dashboard containing the following rendered information:
    -	Classes the user has created on the sidebar
    -	Current decks created within the first class on the list selected on the sidebar

## Classes
-	When a user clicks on an asset listed on the main dashboard, the main page will render the class details, such as the decks included in the class.
- Clicking on the about section on the main page will show detailed information regarding the selected class
- From here the user will be able to start viewing, creating, editing and deleting decks associated with the class if they are the class/deck creator

## Decks
- On the main dashboard for a class,, users can view all decks in the class as well as add new decks, edit existing decks or remove decks from a class if the logged in user is the original creator of the deck
- On the main dashboard for a class, clicking on a deck will take users to the deck details page
- Users will be able to view all cards within a deck on the deck details page

## Cards
- On the deck details page, a user is able to view all created cards within the deck.
- Users who have created the deck are also able to add, modify or remove cards from the deck
- Users can use these cards to study topics outlined in the class description or deck details

## Mastery Score
- On the deck browse/study page, a user is able to reveal card answers and assign a mastery score to each card.
- Users who have created the mastery record are also able to update and delete their mastery scores for decks and classes.
- Users can view their mastery scores for cards in a deck as indicated by color coded borders matching the colors of the mastery scores when in the browse/study feature

## Adding other user classes to the dashboard (Planned additional feature)
- Users will be able to add other classes created by other users to their dashboard to use as study material.
- Classes, decks and cards from other users will not be able to be edited.

## Study (Planned additional feature)
- Users will be able to study decks by clicking the study button for a deck. 
- Users will be able to provide feedback on their confidence for the deck cards and receive feedback of their mastery of each class on the main dashboard