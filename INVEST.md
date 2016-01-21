**INVEST**

Cody: As a user I want a deck of cards so that I can play card games.

Nawaf: As a user I want to be able to deal cards so that I can deal to the player. (Original was draw a card so that I can have cards to deal to the player)

Charles: As a user I want to check if cards are of the same suit so that I can remove all but the highest.

Paul: As a user I want to be able to keep score so that I can keep track of how well I am doing.

**Natasha: As a user, I want to be able to shuffle cards, so that I can play card games.**
**Independent**
As long as the deck of cards is an array of structs/objects with a rank and a suit, just like in a regular card game, this is a fairly stand alone function. It just needs to be able to access the deck.
**Negotiable**
The type of card game is not defined since shuffling is something that is used in most card games. Therefore, if there is a project, or another card game that needs this function it would be easy to bring in. 
**Valuable**
This is valuable because if one does not shuffle the deck, the next card in the draw pile would be very predictable and the game would lose its interest.
**Estimable**
This can all be done in one function and in a relatively small amount of code if done correctly. It also needs to include something of a random factor so that the shuffled order is not always the same.
**Small**
As mentioned above, this story should be able to fit into one function.
**Testable**
Testing would be fairly simple. The original array of cards, or deck, would just have to be compared against the shuffled deck. There would have to be a difference between the two, but the number of cards (the number of ranks and the number of suits) should stay the same.


