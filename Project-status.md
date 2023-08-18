The all remaining tasks to complete are written below (tasks are split by the [[scenes|scenes]]):

1. **MAIN MENU** (DONE)
2. **STAGE SELECTION**
	- [ ] Refactoring of code
		- [ ] StageSelectionInput
	- [X] Return to the main menu
	- [X] Automatic load of JSON files in directory
	- [X] Inclusion of case when there are no stages to select
	- [X] Check of input modifying the stage number if no stages found
	- [X] Fast scroll of the stage numer when one of keys is being held
3. **STAGE**
	- [ ] Music
	- [ ] Player 1
		- [ ] Graphics of the player robot for every rank
	- [ ] Player 2
		- [ ] Input
		- [ ] Spawn
		- [X] Points gain
		- [ ] Sprite sheet
		- [ ] Bullet prefab
		- [ ] Graphics of the player robot for every rank
	- [ ] Bug fixes
		- [X] Bonus placement in inaccessible areas
		- [ ] Getting stuck by enemies after changing direction (occurs randomly)
		- [ ] Clash of enemies when one of them is placed on a spawner and it spawned the other one
		- [ ] No bullet movement when the player change movement direction and steps on slippery floor tiles
		- [ ] Clash of timer events when the nuke is destroyed as soon as defeated the last enemy (the score scene is loaded before the "Game Over" text stops moving)
	- [ ] Adjustments
		- [X] Balance of the player robots statistics on every rank
		- [X] Growth of difficulty everytime when beaten the last stage
		- [X] Color lerp of the bonus enemy robot dependant of time scale
		- [X] Ignoring defeated enemies by players when the game is already lost (case when the player defeats an enemy before the "Game Over" text starts moving)
		- [ ] Exclusion of tiles from stage data in occupied places (the nuke with bricks tiles surrounding it & spawners)
	- [X] Optimisations
		- [X] BonusRenderer (replacement of the Update method with the InvokeRepeating to avoid calls per frame)
		- [X] PlayerRobotMovement (update of collision detector rotation only once when it is necessary)
	- [ ] Sound effects
		- [ ] Game pause
		- [ ] Bonus spawn
		- [ ] Robot damage
		- [ ] Bonus collect
		- [ ] New high score
		- [ ] Nuke destruction
		- [ ] Player robot idle
		- [ ] Player robot shoot
		- [ ] Player robot movement
		- [ ] Enemy robot destruction
		- [ ] Player robot destruction
		- [ ] Player robot life receive
		- [ ] Player robot bullet object destruction
	- [X] Flexible input
	- [ ] Gameplay tests
	- [ ] New enemy types
	- [ ] Refactoring of code
		- [X] BonusTrigger
		- [ ] StageManager (reduction of code complexity, decomposition of the class)
		- [ ] StageUIManager (reduction of code complexity, resetting both players' lists of defeated enemies when the stage starts, methods for updating counters separately)
		- [X] PlayerRobotRank
		- [ ] EnemyRobotFreeze (editing movement directly outside of the EnemyRobotMovement script)
		- [X] EnemyRobotHealth
		- [ ] EnemySpawnManager (reduction of code complexity)
		- [X] EnemyRobotMovement
	- [ ] New implementations
		- [ ] Graphical representation of current difficulty tier when the stage begins
		- [ ] Player robot telefragging when it is placed on one of enemy spawners which spawned an enemy
	- [X] Compatibility for every aspect ratio
4. **SCORE**
	- [ ] Refactoring of code
		- [ ] ScoreUIManager
	- [ ] Points count for the player 2
	- [ ] Sound effect of counted points
	- [X] Compatibility for every aspect ratio
5. **GAME OVER**
	- [ ] Music
6. **HIGH SCORE**
	- [ ] Music
	- [X] Refactoring of code