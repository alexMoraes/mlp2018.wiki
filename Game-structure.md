This page describes the phases of the game, the structure of the player turn and the steps of the attack resolution.

##  The game
This is the basic game structure.
[[https://github.com/alexMoraes/mlp2018/blob/master/report/images/Model__Game__Game_1.jpg]]

### Determine player order
The order of play is determined at random.

### Hand out initial tiles
Each player starts the game with a random selection of tiles. The player then places one army on each of their tiles.

### Hand out player missions
In a Secrete Mission game, the player starts the game with a random mission drawn from the Secrete Mission deck.

## The turn
In each player turn the following actions are taken.
[[https://github.com/alexMoraes/mlp2018/blob/master/report/images/Model__Turn__Turn_2.jpg]]

### Regular armies
On the beginning of each turn, the player receives 3 armies or a number corresponding to 1/3 of his controlled territories rounded down, whichever is bigger.

### Redeem cards
If a player have three matching cards, they may be traded for armies to be placed in this turn. The amount of armies a set of cards worth depends on the previous trades:
* 1st trade: 4 armies
* 2nd trade: 6 armies
* 3rd trade: 8 armies
* 4th trade: 10 armies
* 5th trade: 12 armies
* 6th trade: 15 armies
* subsequent trades: 5 armies more than the last trade.

If one of the cards traded depicts an territory owned by the player, the trade is worth 2 bonus armies to be placed on that territory only.

If the player have 5 or more cards, the trade is mandatory.

### Bonus armies
If a player controls an entire continent, the player receives bonus armies to place on territories belonging to that continent only.

### Army placement
The player must place all the armies received this turn in territories he or she controls. There is no upper bound to how many armies a territory may hold. Armies received in trades or as bonus for controlling a continent mus follow the respective placement rules.

### Attack
On each turn the player may attack with any controlled territory as long as that territory contain at least one army (occupation army).

### Reposition
After all attacks are resolved, the player may choose any number of armies in one (and only one) territory he or she controls and move them to an adjacent territory he or she controls as long as at least one army (occupation army) is left on each territory.

### Receive prize
If the player conquered at least one territory this turn, they receive one (and only) card at the end of the turn.

### Check objectives
In a World Domination game the player who, at the end of his turn, controls every territory wins the game.

In a Secrete Mission game the player who, at the end of his turn, meets the requirements of his mission card wins the game.

## The attack phase
When attacking, the players take the following actions
[[https://github.com/alexMoraes/mlp2018/blob/master/report/images/Model__Attack__Attack_4.jpg]]

## References
* [Risk rules](https://www.hasbro.com/common/instruct/risk.pdf)