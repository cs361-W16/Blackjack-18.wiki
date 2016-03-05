### Format template
Card:  
Conversation:  
Confirmation:  

## User Stories

#### Card: 
* As a player, i would like to have the app deal initial hands to both player and dealer   

#### Conversation: 
* 52 Card deck is necessary in every card game. 
* Shuffle the deck 
* have the first game state resolve 2 cards to player and 1 to dealer   

#### Confirmation: 
* Check that the deck count equals 52 and that no two decks are the same.
* Also check that after the game is initialized that 3 cards are missing from the deck

***

#### Card: 
* As a player, I would like to have the options to hit, stay, split or double down when appropriate  

#### Conversation: 
* Each option will have it's own checks before it can be executed
* **Hit** will be different for each player, as dealer has a hit limit at 16. Any higher, his turn is resolved. Player is 21.  
* **Stay** Resolves player's turn.  
* **Split** allows the player to split current hand into two separate hands if they are of same face or value. Player adds same betting value, and plays hands out as normal (same rules each hand).
* **Double Down** double's player's bet, draws one extra card, and resolves turn.  


#### Confirmation: 
* Check if each option via web interface so that the code works correctly described above.

***

#### Card: 
* As a player, the dealer should follow the dealer rules as stated in "Dealer Rules"  

#### Conversation: 
* A dealer is necessary in every game of Blackjack
* Aces initially value for 11 unless on bust
* Dealer should stand on 17 
* Dealer should hit on anything less than 17
* Players win or lose depend on the value of the dealer
* Players can tie with the dealer and not lose money

#### Confirmation: 
* We can test this by checking each requirement after each card is dealt to the dealer  

***

#### Card: 
* As a player, I would like to bet againest the computer to gain fake money   

#### Conversation: 
* A banking system should be involved with the user
* The user will start off with an initial value of $200 
* the user can bet with 1, 5, 10, 20 increments
* When the user wins, they will win a multiplier of their bet
* If user has Black Jack, their winnings is 1.5x
* when the user loses, they lose whatever they bet

#### Confirmation: 
* Check that the initial value is 200
* check that the value cannot go below 0



