This page describes the phases of the game, the structure of the player turn and the steps of the attack resolution.

##  THE GAME
This is the basic game structure.
[[https://github.com/alexMoraes/mlp2018/blob/master/report/images/Model__Game__Game_1.jpg]]

### Determine player order
The order of play is determined at random.

### Hand out initial tiles
Each player starts the game with a random selection of tiles. The player then places one army on each of their tiles.

### Hand out player missions
In a Secrete Mission game, the player starts the game with a random mission drawn from the Secrete Mission deck.

## THE TURN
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

## THE ATTACK PHASE
When attacking, the players take the following actions. The player may perform any number of attacks in a turn as long as they own at least one territory with more than one army.

[[https://github.com/alexMoraes/mlp2018/blob/master/report/images/Model__Attack__Attack_4.jpg]]

### Select source territory
Any territory with more than one army is eligible as a source of an attack.

### Select target
The target of an attack may be any territory owned by an opponent that is adjacent to the source of the attack.

### Dice roll
The attacker rolls 1, 2 or three dice and there must be one army on the source territory for each dice chosen plus one occupation army. The defender rolls 1 or two dice and there must by one army on the defending territory for each dice chosen. The two players rolls their dice at the same time.

If one player chose more dice than the other, they discard the smallest rolls until both players have the same number of dice rolls.

The rolls are than compared to determine the outcome of the attack. The biggest attack roll is compared with the biggest defending roll. If the attack roll is bigger than the defending roll, the defender loses one army. If the defending roll is equal or bigger, the attacker loses one army. This process is repeated for the next biggest rolls of both sides until all rolls are compared.

### Outcome
If the defending territory is left with no armies, the attacking player moves all the armies used in the attack that were not lost to the now conquered territory.

## References
* [Risk rules](https://www.hasbro.com/common/instruct/risk.pdf)