The all remaining tasks to complete are written below (tasks are split by the [[scenes|scenes]]):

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
		- [ ] Getting stuck by enemies after changing direction (occurs randomly)
		- [X] Respawn of the player one robot when the player two robot is defeated
		- [ ] Clash of enemies when one of them is placed on a spawner and it spawned the other one
		- [ ] No bullet movement when the player change movement direction and steps on slippery floor tiles
		- [ ] Clash of timer events when the nuke is destroyed as soon as defeated the last enemy (the score scene is loaded before the "Game Over" text stops moving)
	- [X] Adjustments
	- [X] Optimisations
	- [ ] Sound effects
		- [ ] Game pause
		- [ ] Bonus spawn
		- [X] Robot damage
		- [ ] Bonus collect
		- [ ] New high score
		- [ ] Nuke explosion
		- [ ] Player robot idle
		- [ ] Player robot shoot
		- [ ] Player robot movement
		- [ ] Enemy robot explosion
		- [ ] Player robot explosion
		- [ ] Player robot life receive
		- [ ] Player robot bullet object explosion
		- [ ] Player robot enter on slippery floor
	- [X] Flexible input
	- [ ] Gameplay tests
	- [X] New enemy types
	- [ ] Refactoring of code
		- [X] BonusTrigger
		- [ ] StageManager (reduction of code complexity, decomposition of the class, resetting both players' lists of defeated enemies when the stage starts)
		- [X] StageUIManager
		- [X] PlayerRobotRank
		- [ ] EnemyRobotFreeze (editing movement directly outside of the EnemyRobotMovement script)
		- [X] EnemyRobotHealth
		- [ ] EnemySpawnManager (reduction of code complexity)
		- [X] EnemyRobotMovement
	- [X] New implementations
	- [X] Compatibility for every aspect ratio
4. **SCORE**
	- [ ] Refactoring of code
		- [ ] ScoreUIManager
	- [ ] Points count for the player 2
	- [X] Sound effect of counted points
	- [X] Compatibility for every aspect ratio
	- [X] Count of another enemy types when there are many of them
5. **GAME OVER** (DONE)
6. **HIGH SCORE** (DONE)