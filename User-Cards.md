**Cody:**
As a user I want a deck of cards so that I can play card games.

Conversation: In order to even play the game the user needs to have access to some sort of deck. This does not need to be super complex. It would need a couple of classes because Java does not have structs. This shouldn't be too terrible to implement.

Confirmation: A working class that has a function that returns a Card object with information about the card's face and suit. This should be a full deck of cards that are all different with the four suits and for each suit it would have 13 cards.

**Nawaf:**
As a user I want to be able to deal cards so that the user can continue play. (Original was draw a card so that I can have cards to deal to the player)

Conversation: We need to populate the web page with new cards on top of the old ones whenever the user click on the deal button. So I need to use jQuery to send a get request whenever the user click the deal button and draw for cards from the deck.

**Charles:**
Card: As a user I want to check if cards are of the same suit so that I can remove all but the highest.

Conversation: At most we will have to check four cards at a time; one for each column. once we find cards with a matching suit we need to delete all cards except the one with the highest value. Each time we delete cards, we will most likely be "unearthing" new cards from underneath the deleted cards. Because of this, we will need to make sure we continue checking for matches until no more after a round of deletions is made. 

Confirmation: test by checking the cards left over once the matching/deleting cycle has completed. if everything went well, there should be no matching suits of any kind.

**Paul:**
Card: As a user I want to be able to keep score so that I can keep track of how well I am doing.

Conversation: The score has to equal the amount of cards removed from the board by the end of the game. Every time a card is removed from the grid and no longer in play, the score counter is incremented by 1.

Confirmation: Test by checking if score has been incremented by 1 when a card has been removed from the grid.


**Natasha:**
Card: As a user, I want to be able to shuffle cards, so that I can play card games.

Conversation: I want to have 52 cards. This would be deck consisting of Ace through King, with suits of diamonds, spades, clubs, and hearts. This should stay the same, just the order of the cards themselves should change in the deck.

Confirmation: Test by checking to make sure that the number of cards and the contents of each card can still match up with the original. The order of the cards is the only thing that should change.