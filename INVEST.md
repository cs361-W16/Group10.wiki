**INVEST**

**Cody:** As a user I want a deck of cards so that I can play card games.
**Independent** The deck does not rely on any other aspect of the program.
**Negotiable:** The implementation of the deck is flexible, but the deck is integral to the program.
**Valuable:** The deck is certainly valuable to the user and can be reused outside of the program.
**Estimable:** The requirements for a deck are not large. A simple draw function that returns a card out of the deck is not a huge deal.
**Small:** The codebase required to make a simple deck is not large.
**Testable:** It is very easy to test if the deck is working, because you interact with the object in a very straightforward manner.

**Nawaf**: As a user I want to be able to deal cards so that I can deal to the player. (Original was draw a card so that I can have cards to deal to the player)

**Independent:** My function is generally independent.I interact with the view to populate the page with new cards overtime the user click on the dealing button. But I need to use some of the functionality that my teammates made.
**Negotiable:** This functionality is definitely reusable because it's fairly general to send post or get request.
**Valuable:** It's definitely  a valuable functionality to have. Without the dealing functionality the game will not be possible to be played.
**Estimable:** This functionality can be estimable but it's hard to get an accurate time for it. Because, sending information from the view to the model can be little complicated.
**Small:** This future is small and valuable in the same time. It can fit in a 3*5 inch card. It's rely on other teammate.
**Testable:** This future can be tested by clicking on the deal button and the web page should have new cards populated on the once before. We should be able to use it until the cards finish.

Charles: **As a user I want to check if cards are of the same suit so that I can remove all but the highest.**

**Independent:** This function will only be interacting with the tail end of each column, thus all this function will interact with is the class of columns and the objects therein.  
**Negotiable:** hypothetically, this function could be easily edited to fit any card game that has a solitar-esque style of play. meaning that it relies on matching cards at the tail of a set of columns.\
**Valuable:** this is valuable because it is the way the user will progress in the game. without finding and deleting matches, this would be less of a game and more of a simulation of four random columns of cards.
**Estimable:** This should be reasonably straightforward. we can work with manipulating a pair of list in a way similar to a pathing algorithm.
**Small:** This feature should be able to rely on one function and one or two dynamically created lists.
Testable: Testing should be reasonably straightforward. all we need to do is give the function a few board layouts and check that there are no remaining matches in the bottom on the columns. we could also insure that the function deleted the expected amount of cards once it has run it's course.\

Paul:  **As a user I want to be able to keep score so that I can keep track of how well I am doing.**

**Independent:** The score only needs to increment when it is called. It does have to be called by the remove function though.
**Negotiable:** This score class can be used in any game with an incrementing score. All the score does is increment by one, so it is easy to implement at any time.
**Valuable:** The value of having a score is so that you know how well you did if you won the game. Without the game the score is still playable, but now people can compete for high scores.
**Estimable:** This feature is small and independent, so it shouldn't take long to implement. 
**Small:** This feature should only have a few functions. Just an initialization function and an addition function to add to the score.
**Testable:** This feature is very easy to test, if calling the addScore function increments the score by 1, then the feature works.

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