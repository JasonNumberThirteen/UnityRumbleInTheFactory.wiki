# Main Menu
> Accessible from: at start, [[Game Over|game-over]], [[High Score|high-score]]

The main menu scene is a scene launched at the start of the application. It consists of the game logo, animated cursor indicating currently selected option and several texts displaying the player 1 score, the player 2 score (**only when the 2 players mode was selected**), current high score, three options to choose from and credits.

![Main menu](https://github.com/JasonNumberThirteen/UnityRumbleInTheFactory/blob/main/Screenshots/MainMenu.png?raw=true)

## Option selection
The player can select one of three available options:
* 1 PLAYER,
* 2 PLAYERS,
* EXIT\*.

The first two options initialise the [[stage selection scene|Stage-Selection]]. The last one quits the application.

> \* - there was the "**Construction**" option in the original game, however it was replaced with the "**Exit**" (click [[here|differences-to-the-original-game]] to display more information)
### 1 Player
One player mode sends a trigger signal to the game to hide some objects being active only for the second player. It allows you to start the game only for one player.
### 2 Players
Two players mode triggers the game to enable objects exclusive to this game mode. It allows you to start the game in cooperation with another player.
### Exit
Exit the game.