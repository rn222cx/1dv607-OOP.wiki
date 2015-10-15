To implement the Soft 17 rule, we added a new class in the rules package that is connected to the interface IHitStrategy. As in the BasicHitStragtegy there is a method DoHit that checks if the dealer reached the score 17 and has an ace. If that is the case the method returns true which allows the dealer to make another hit. 

We also added new rules for who wins the game. With the help of the interface IWinner we can easily add new rule variants without changing the Dealer. The new rules comes in the form of classes implemented in RulesFactory.

To avoid duplication regarding the code for getting a card from the deck, show the card and give it to a player we created a new method in the Dealer class that handles all that. The method takes two parameters: Boolean determining if card is hidden or not and a Player object determining if the player is the dealer or a regular player. 

To remove the bad dependency between controller and view we created the enum MenuValue that contains the different choices a player of the game can make (new game, hit, stand).

With the help of the interface IBlackJackObserver our controller PlayGame can observ if the player has got a new card or not. If that is the case it sends a message to view to pause the game before the new card is displayed.


