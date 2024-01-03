## Blackbox Testing Table

<table>
<thead>
<tr>
<th>Test Case</th>
<th>What's being tested</th>
<th>Expected Result</th>
<th>Actual Result</th>
</tr>
</thead>
<tbody>
<tr>
<td>1. Test that the game can open/run</td>
<td>Pressing the "run" button to execute the game's code</td>
<td>The game opens</td>
<td>
(actual result)

<br>
<br>

[See evidence table](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Testing#1)
</td>
</tr>
<tr>
<td>2. Test that the user can view the controls of the game</td>
<td>Clicking the "Controls" button on the main menu screen</td>
<td>The user is sent to the "Controls" screen that outlines the game's controls</td>
<td>
(actual result)

<br>
<br>

[See evidence table](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Testing#2)
</td>
</tr>
<tr>
<td>3. Test to see if the user can go back to the main menu from the controls screen</td>
<td>Clicking the "Back" button on t he controls screen</td>
<td>The user is sent to the main menu screen</td>
<td>
(actual result)

<br>
<br>

[See evidence table](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Testing#3)
</td>
</tr>
<tr>
<td>4. Test that the user can start the game</td>
<td>Clicking the "Play" button on the main menu screen</td>
<td>The game starts and sends the user into the first level</td>
<td>
(actual result)

<br>
<br>

[See evidence table](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Testing#4)
</td>
</tr>
<tr>
<td>5. Test that the player can move</td>
<td>Using the WASD keys on the keyboard to move the player sprite in different directions</td>
<td>The player moves in the correct directions</td>
<td>
(actual result)

<br>
<br>

[See evidence table](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Testing#5)
</td>
</tr>
<tr>
<td>6. Test that the player can attack</td>
<td>(Update when controls of the "attack" action have been decided)</td>
<td>The player carries out an "attack"</td>
<td>
(actual result)

<br>
<br>

[See evidence table](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Testing#6)
</td>
</tr>
<tr>
<td>7. Test that the player can collect items</td>
<td>(Update when collectable items are decided)</td>
<td>The player can collect items</td>
<td>
(actual result)

<br>
<br>

[See evidence table](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Testing#7)
</td>
</tr>
<tr>
<td>8. Test to see if the user can open the inventory</td>
<td>(Update when the control to open the inventory is decided)</td>
<td>(expected result)</td>
<td>
(actual result)

<br>
<br>

[See evidence table](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Testing#8)
</td>
</tr>
<tr>
<td>9. Test that the player can use items out of the inventory </td>
<td>(Update when the control for using items is decided)</td>
<td>The player can use items</td>
<td>
(actual result)

<br>
<br>

[See evidence table](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Testing#9)
</td>
</tr>
<tr>
<td>10. Test to see if the player's health attribute can go down </td>
<td>Letting the player be attacked by an enemy</td>
<td>(expected result)</td>
<td>
(actual result)

<br>
<br>

[See evidence table](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Testing#10)
</td>
</tr>
<tr>
<td>11. Test to see if the player's health attribute can go up </td>
<td>Using an item or picking up a collectable that can restore health </td>
<td>The player's health goes up (however, keep in mind that it shouldn't go past the max which is likely to be 100)</td>
<td>
(actual result)

<br>
<br>

[See evidence table](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Testing#11)
</td>
</tr>
<tr>
<td>12. Test that enemies can be attacked/eliminated</td>
<td>Using the "attack" action as the player on an enemy's hitbox</td>
<td>The enemy is attacked and/or eliminated</td>
<td>
(actual result)

<br>
<br>

[See evidence table](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Testing#12)
</td>
</tr>
<tr>
<td>13. The player can interact with the "shop" </td>
<td>Moving the player sprite up to the "shop" area (update if a control is needed to access the shop) and selecting items to unlock/purchase</td>
<td>(update when shop is more developed in design) The shop UI should open and allow for the player to interact</td>
<td>
(actual result) 

<br>
<br>

[See evidence table](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Testing#13)
</td>
</tr>
<tr>
<td>14. The player can progress to the second level </td>
<td>'Completing' the first level/Unlocking the way to the second level</td>
<td>The player sprite is moved to the second level</td>
<td>
(actual result)

<br>
<br>

[See evidence table](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki//Testing#14)
</td>
</tr>
<tr>
<td>15. Test that the player can complete the game </td>
<td>After the 'boss' has been defeated, collecting the end item</td>
<td>The game ends and the player is sent to a "Game Completion" screen</td>
<td>
(actual result)

<br>
<br>

[See evidence table](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Testing#15)
</td>
</tr>
<tr>
<td>16. Test that the player can "die"</td>
<td>Letting the player be attacked until all of their health points are lost</td>
<td>The player sprite's death animation is played</td>
<td>
(actual result)

<br>
<br>

[See evidence table](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Testing#16)
</td>
</tr>
<tr>
<td>17. Test to see if the game over screen appears when the player loses all of their lives </td>
<td>Letting the player be attacked until all of their health points are lost</td>
<td>The game over screen is displayed after the player's death animation plays</td>
<td>
(actual result)

<br>
<br>

[See evidence table](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Testing#17)
</td>
</tr>
<tr>
<td>18. Test that the player can close/exit the game </td>
<td>Clicking the "x" or "close" button on the game's window</td>
<td>The game is closed</td>
<td>
(actual result)

<br>
<br>

[See evidence table](https://github.com/100152067-ArchieFarrell/CO452-PR1/wiki/Testing#18)
</td>
</tr>
</tbody>
</table>

## Evidence Table
<table>
<thead>
<tr>
<th>Test Case Number</th>
<th>Evidence (Screenshots)</th>
</tr>
</thead>
<tbody>
<tr>
<td>

### 1

</td>
<td>

![#1](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/bb77b2e0-4eb2-4f5a-a503-e7406f7f9afa)


</td>
</tr>
<tr>
<td>

### 2

</td>
<td>

![#2](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/600ea75b-c28e-44ca-8651-88dbb5107ccf)


</td>
</tr>
<tr>
<td>

### 3

</td>
<td>

![#2](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/29dfd01b-6ebd-41c4-8be4-d83808cdeb14)


</td>
</tr>
<tr>
<td>

### 4

</td>
<td>

![#1](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/699ac21a-d0a2-4dad-9ebc-148034e0dc45)


</td>
</tr>
<tr>
<td>

### 5

</td>
<td>

![#5](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/9c308ebf-f01c-42a8-aa6b-90e495481a6c)


</td>
</tr>
<tr>
<td>

### 6

</td>
<td>

![#6](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/a1ae711b-833d-4d21-9afb-00789dea1c7b)


</td>
</tr>
<tr>
<td>

### 7

</td>
<td>

![Attack and Helath down](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/cee5c2ff-9966-4912-be16-4f25cd797691)


</td>
</tr>
<tr>
<td>

### 8

</td>
<td>

![Shop,Inv](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/d1948c66-6e9a-40c2-80ee-ba671903e913)


</td>
</tr>
<tr>
<td>

### 9

</td>
<td>

![INV use](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/cd974853-f011-4bf1-a633-e5ad294bd66c)


</td>
</tr>
<tr>
<td>

### 10

</td>
<td>

![Health Loss](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/993895e3-1aac-476a-94b5-924ba0fd4a5e)


</td>
</tr>

<tr>
<td>

### 11

</td>
<td>

(image/gif/video of testing)

</td>
</tr>

<tr>
<td>

### 12

</td>
<td>

![Attack and Helath down](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/cee5c2ff-9966-4912-be16-4f25cd797691)

</td>
</tr>

<tr>
<td>

### 13

</td>
<td>

![Shop,Inv](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/d1948c66-6e9a-40c2-80ee-ba671903e913)


</td>
</tr>

<tr>
<td>

### 14

</td>
<td>

![l2](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/a0d310d7-f8d5-401a-9e2a-306cba588761)


</td>
</tr>
<tr>
<td>

### 15

</td>
<td>

(image/gif/video of testing)

</td>
</tr>
<tr>
<td>

### 16

</td>
<td>

![Death](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/3043c61e-559b-4f9e-b8da-f3870d30cb03)


</td>
</tr>
<tr>
<td>

### 17

</td>
<td>

![Death](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/3043c61e-559b-4f9e-b8da-f3870d30cb03)


</td>
</tr>
<tr>
<td>

### 18

</td>
<td>

![#18](https://github.com/100152067-ArchieFarrell/CO452-PR1/assets/98536488/355958e1-bf9c-402f-8fa3-c973d7294908)


</td>
</tr>
</tbody>
</table>