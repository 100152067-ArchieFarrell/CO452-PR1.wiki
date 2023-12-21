## Features
### Main Features

* [Level 1](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Features#level-1)
* [Player Health](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Features#player-health)
* [Inventory (Collecting, storing and using items)](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Features#inventory-collecting-storing-and-using-items)
* [Enemies (opposition)](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Features#enemies-opposition)

### Extra Features

* [Shop System](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Features#shop-system)
* [Level 2 and Boss Battle](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Features#level-2-and-boss-battle)

***

## Level 1

(Feature description)

![image](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/a94d69a4-282e-4704-b034-e7bf815f303d)

***
## Player Health

The player has a health bar that can increase or decrease depending upon different scenarios in the game. For example, if the player is attacked by an enemy they will lose health and if the player consumes a health-boosting item they will gain health. The maximum amount of health is 50 and when the health bar reaches 0, the player will "die".

As the health bar decreases, the colour of it will change to reflect how urgent it is that they use a health potion: it will start at green, go to amber and then red. 

<img width="70" alt="image" src="https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/8c47a9d8-f175-4e47-8f45-229a1a053e74">

***
## Inventory (Collecting, storing and using items)

The player can collect, store and use items through the use of the inventory system. They are able to open up the inventory through the press of the "e" key and navigate through their items and select the one they want to use.

![image](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/99d3dc5c-81f4-4411-a450-e89723ade099)
<img width="256" alt="image" src="https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/f3bbe9ec-ca3f-420b-86eb-afe4dac7606a">

***
## Enemies (opposition)

The Enemies follow the player and they come in waves after the player has talked with the shopkeeper once, there will be a break between each wave of about 30 seconds to a minute to give the player time to prepare for the next wave. 

The speed and health of the enemies are randomly generated upon spawn and attack the player in order to lower their health. The combat system works by measuring if an enemy is colliding with the player: if the player is attacking and vanquishes the enemy then the enemy will be despawned and if the player isn't attacking then the enemy will take health from the player. 

(Feature images)

***
## Shop system

The player can purchase items through the shop system in the game, these items will go into their inventory. In order to purchase items, they need to acquire coins which are dropped by enemies. 

The shop offers three items: Health potions, strength potions and a key. Health potions restore some of the players health and cost 10 coins, strength potions give the player a "strength point" (max of 5 strength points starting from a base of 1) which increases their attack damage against enemies and the key to the dungeon costs 100 coins and allow for the player to access the 2nd level.  

(Feature images)

***
## Level 2 and Boss Battle

The second level is very simple and more of just a "boss room". It takes on the appearance of a dungeon and follows the same dimensions as the first level. The only enemy featured in this level is the boss which is an instance of an enemy with a different appearance, higher health, higher strength and higher speed. Once the player defeats the boss, they will be rewarded with 500 coins (or a "treasure") and the game will then end.

(Feature images)

***