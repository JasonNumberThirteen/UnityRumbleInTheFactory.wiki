# Main Menu
> Accessible from: [[Boot|boot]], [[Game Over|game-over]], [[High Score|high-score]]

The main menu scene is a scene launched at the start of the application. It consists of the game logo, animated cursor indicating currently selected option and several texts displaying the player 1 score, the player 2 score (**only when the 2 player mode was selected**), current high score, three options to choose from, credits and the game version in the bottom right corner.

![Main menu](https://github.com/JasonNumberThirteen/UnityRumbleInTheFactory/blob/main/Screenshots/MainMenu.png?raw=true)

## Option Selection
The player can select one of three available options:
* 1 PLAYER,
* 2 PLAYERS,
* EXIT\*.

The first two options initialise the [[stage selection scene|Stage-Selection]]. The last one quits the game.

> \* - there was the "**Construction**" option in the original game, however it was replaced with the "**Exit**" (click [[here|differences-to-the-original-game]] to display more information)
### 1 PLAYER
One player mode allows you to start the game only for one player. It hides some objects being active only for the second player.
### 2 PLAYERS
Two player mode allows you to start the game in cooperation with another player. In this mode, you can gain bonus points after beating the stage for defeating highest number of enemies.
### EXIT
Closes the application. This option is not available for WebGL platform.