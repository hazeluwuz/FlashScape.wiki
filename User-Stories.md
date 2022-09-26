# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up modal.
  * When I'm on the home page:
    * I would like to be able to click a button to bring up a sign-up modal
    * When I'm in the sign-up modal
        * I would like to be able to enter my first name, last name, email, username, and preferred password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality

    * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in modal.
  * When I'm on the home page:
    * I would like to click a button to bring up a log in modal.
    * When I'm on the log-in modal
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-up modal:
      * I would like the website to inform me of the validations I failed to pass.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the login modal to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the login modal:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the side bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the splash page.
      * So that I can easily log out to keep my information secure.

## Classes

### Create Classes

* As a logged in user, I want to be able to create new Classes.
  * When I'm on the `/dashboard` page:
    * I can create a new Class via a button on the side navbar.
      * So that I can create an organized grouping of my study decks.

### Viewing Classes

* As a logged in user, I want to be able to view a selection of my created classes.
  * When I'm on the `/dashboard` page:
    * I can view a list of my classes on the side bar.
      * So that I can easily access my created classes

* As a logged in user, I want to be able to view a specific Class and its associated Decks.
  * When I'm on the `/dashboard/:classId` page:
    * I can view the content of the Class, as well as the associated Decks.
      * So that I easily read and interact with the class and it's associated decks.

### Updating Classes

* As a logged in user, I want to be able to edit my Classes by clicking an Edit button associated with the Class on the ClassDetail page.
  * When I'm on the `/dashboard/:classId`, or `/dashboard/:classId/decks` pages:
    * I can click the pencil icon next to the Class Name to make permanent changes to Class I have posted.
      * So that I can fix any errors I make in my Classes.

### Deleting Classes

* As a logged in user, I want to be able to delete my Classes by clicking a Delete button associated with the Class.
  * When I'm on the `/dashboard/:classId`, or `/dashboard/:classId/decks` pages:
    * I can click an 'X' icon next to the class name in the navbar to permanently delete a Class I have posted.
      * So that I can clear my classes once I no longer required them

## Decks

### Creating Decks

* As a logged in user, I want to be able to create a new deck associated with a Class I have created
  * When I'm on the `/dashboard/:classId/decks` page:
    * I can click a "Create New Deck" button to bring up a Deck Creation Modal
      * So I can create a deck to group together my future flashcards


### Viewing Decks

* As a logged in user, I want to be able to view a list of my created decks
  * When I am on the `/dashboard/:classId/decks` page
    * I want a list of my created decks that I can click through
      * So that I can select a specific deck to study


### Updated Decks

* As a logged in user, I want to be able to update a deck I have created
  * When I am on the `/dashboard/:classId/decks/:deckId` page
    * I can click a pencil icon next to the decks name to bring up an edit modal
      * So I can correct any errors or rename my Decks


### Delete Decks

* As a logged in user, I want to be able to delete a deck I have created
  * When I am on the `/dashboard/:classId/decks/:deckId/` page
    * I can click a dropdown menu that contains a "delete" button
      * So I can remove decks I am no longer using


## Cards

### Creating Cards

* As a logged in user, I want to be able to create flashcards associated to the decks I have made
  * When I am on the `/dashboard/:classId/decks/:deckId/edit` page
    * I can click a "Create New Card" button to bring up a card creation modal
      * So I can create new flashcards for my deck to study


### Reading Cards
* As a logged in user, I want to be able to 'study' the cards I have created
  * When I am on the `/dashboard/:classId/:deckId/study`
    * I would like to be able to view the cards in order via a "next/prev" button/icon
    * I would like there to be a reveal answer button below the card
      * After clicking "reveal" I would like there to be a "rating" selection for how confidennt I am in my answer.
        * So I can keep track of my progress


### Updating/Deleting Cards
* As a logged in user, I want to be able to edit/delete the cards I have created
  * When I am on the `/dashboard/:classId/:deckId/edit` page
    * I'd like a list of all cards belonging to the deck
      * I'd like two buttons to either edit or delete the card
        * So I can adjust any cards I need to, and remove cards I no longer need
