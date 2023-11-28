All the remaining tasks to complete are written below (they are split by the [[scenes|scenes]]):

1. **MAIN MENU** (DONE)
2. **STAGE SELECTION** (DONE)
3. **STAGE**
	- [X] Music
	- [ ] Player 1
		- [ ] Graphics of the player robot for every rank
	- [ ] Player 2
		- [X] Input
		- [X] Spawn
		- [X] Points gain
		- [X] Sprite sheet
		- [X] Bullet prefab
		- [ ] Graphics of the player robot for every rank
	- [ ] Bug fixes
		- [X] Bonus placement in inaccessible areas
		- [ ] Lock of player robot movement when the game is paused
		- [ ] Getting stuck by enemies after changing direction (occurs randomly)
		- [X] Respawn of the player one robot when the player two robot is defeated
		- [ ] Lock of the player robot movement when it touches a slippery floor tile
		- [X] Sound play of enemy robots explosion when collected the destruction bonus
		- [ ] Doubled count of defeated enemy when two bullets destroys it in the same time
		- [ ] Clash of enemies when one of them is placed on a spawner and it spawned the other one
		- [ ] No bullet movement when the player changes movement direction and steps on slippery floor tiles
		- [ ] Clash of timer events when the nuke is destroyed as soon as defeated the last enemy (the score scene is loaded before the "Game Over" text stops moving)
	- [ ] Adjustments
		- [ ] Sound play when the player bullet hit metal tile
		- [ ] Disable of the player robot movement sound when won the stage
		- [ ] Play of the correct player robot movement sound dependant of all the players
	- [X] Optimisations
	- [ ] Sound effects
		- [ ] Game pause
		- [X] Bonus spawn
		- [X] Robot damage
		- [X] Bonus collect
		- [ ] Nuke explosion
		- [X] Player robot idle
		- [X] Player robot shoot
		- [X] Player robot movement
		- [X] Enemy robot explosion
		- [ ] Player robot explosion
		- [X] Player robot bullet hit
		- [ ] Player robot life receive
		- [ ] Player robot bullet tile hit
		- [ ] Player robot enter on slippery floor
	- [X] Flexible input
	- [ ] Gameplay tests
	- [X] New enemy types
	- [ ] Refactoring of code
		- [X] BonusTrigger
		- [X] StageManager
		- [X] StageUIManager
		- [X] PlayerRobotRank
		- [ ] EnemyRobotFreeze (editing movement directly outside of the EnemyRobotMovement script)
		- [X] EnemyRobotHealth
		- [X] EnemySpawnManager
		- [X] EnemyRobotMovement
	- [X] New implementations
	- [X] Compatibility for every aspect ratio
4. **SCORE**
	- [X] Refactoring of code
	- [ ] Points count for the player 2
	- [X] Sound effect of counted points
	- [X] Compatibility for every aspect ratio
	- [X] Count of another enemy types when there are many of them
5. **GAME OVER** (DONE)
6. **HIGH SCORE** (DONE)