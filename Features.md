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

Level 1 takes on a "forest" appearance and is quite simple to navigate. It has a few different paths all leading to the middle of the map where the player originally spawns. When the player first spawns in, they will be put into a "cutscene" of sorts which is more just like informative dialogue presented at the top of the screen, they won't be able to move until this cutscene is over. 

The top left of the map features a shop area which includes a shopkeeper where the player can progress the story and purchase items. The top right of the map has a "lake" to provide more scenery. The bottom left of the map has two "enemy spawning" areas so will be the most "dangerous" area to go towards as a wave starts and the bottom right of the map features the entrance to the "dungeon" which will trigger the second level to start if the player has acquired the key.

<img height="500" alt="Start of level 2" src="https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/a94d69a4-282e-4704-b034-e7bf815f303d">

***
## Player Health

The player has a health bar that can increase or decrease depending upon different scenarios in the game. For example, if the player is attacked by an enemy they will lose health and if the player consumes a health-boosting item they will gain health. The maximum amount of health is 50 and when the health bar reaches 0, the player will "die".

As the health bar decreases, the colour of it will change to reflect how urgent it is that they use a health potion: it will start at green, go to amber and then red. 

<img width="70" height="65" alt="Full healthbar, green" src="https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/8c47a9d8-f175-4e47-8f45-229a1a053e74">
<img width="70" height="65" alt="Half healthbar, orange" src="https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/145754977/9b159748-84fc-495f-9088-1ddf3488a8d2">
<img width="70" height="65" alt="Low healthbar, red" src="https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/145754977/85d05170-9ecc-4747-a127-25a08df001fb">

***
## Inventory (Collecting, storing and using items)

The player can collect, store and use items through the use of the inventory system. Items can be collected by purchasing them through the shop system. The player is able to open up the inventory through the press of the "e" key, navigate through their items and select the one they want to use.

![image](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/99d3dc5c-81f4-4411-a450-e89723ade099)
<img width="256" alt="Inventory with items" src="https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/145754977/29ea568e-8c4e-4eca-9b48-908c12ebd297">

***
## Enemies (opposition)

The Enemies follow the player and they come in waves after the player has talked with the shopkeeper and gone through the shop introduction "cutscene" once, there will be a break between each wave of about 30 seconds to a minute to give the player time to prepare for the next wave. 

The speed and health of the enemies are randomly generated upon spawn and attack the player in order to lower their health. The combat system works by measuring if an enemy is colliding with the player: if the player is attacking and vanquishes the enemy then the enemy will be despawned and if the player isn't attacking then the enemy will lower the player's health. 

![enemies](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/145754977/8bc0ebe5-7f08-4369-93ff-3d0b91d0f7b6)

***
## Shop system

The player can purchase items through the shop system in the game, these items will go into their inventory. In order to purchase items, they need to acquire coins which are dropped by enemies.

The shop offers three items: Health potions, strength potions and a key. Health potions restore some of the players health and cost 10 coins, strength potions (costing 20 coins) give the player a "strength point" (max of 5 strength points starting from a base of 1) which increases their attack damage against enemies and the key to the dungeon costs 100 coins and allows for the player to access the 2nd level.  

![shopinterface](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/145754977/297224e5-452c-40fa-aaf3-fa949286da40)

***
## Level 2 and Boss Battle

The second level is very simple and more of just a "boss room". It takes on the appearance of a dungeon and follows the same dimensions as the first level. The only enemy featured in this level is the boss which is an instance of an enemy with a different appearance, higher health, higher strength and higher speed. Once the player defeats the boss, they will be rewarded with 500 coins (or a "treasure") and the game will then end. This level both opens and closes with a "cutscene" to set up the boss battle and provide more story context.

<img height="250" alt="Start of level 2" src="https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/145754977/7799f7e8-6474-40b5-9b1d-e37a4c657b0b">

<img height="250" alt="Boss approaching player" src="https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/145754977/77e65af5-8361-440c-8b95-3ed0fc488d5d">

***