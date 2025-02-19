# Stage
> Accessible from: [[Stage Selection|stage-selection]], [[Score|score]]

The stage scene is dedicated to the gameplay. It starts from [[spawning|spawners]] robots, both hostile and player.

Enemies move forward and change direction when they detect any collision like [[tiles|tiles]] blocking the way. They also collide with each other. Every [[robot|robots]] can move around the stage board and fire bullets to destroy obstacles and other entities. The players can fire also to each other causing "friendly fire" effect (they blink for a short time and cannot move, but still can shoot).

From time to time a special enemy spawns which "glows" and [[a bonus|bonuses]] appears when it receives a hit. Click [[here|game-rules]] for more information about the game rules.

![Stage](https://github.com/JasonNumberThirteen/UnityRumbleInTheFactory/blob/main/Screenshots/Stage.png?raw=true)

The [Heads-Up Display](https://en.wikipedia.org/wiki/HUD_(video_gaming) "HUD (video gaming) - Wikipedia") placed to the right side of the screen shows number of remaining enemies to [[spawn|spawners]] (the black icons), the player left lives (the yellow [[robot|robots]] miniature with a counter) and the current stage number (the flag sprite with a counter).

The game ends when all the players dies and have no lives left, the [[nuke|nuke]] is destroyed or defeated all enemies and there are no more to [[spawn|spawners]]. When the player loses, the red "Game Over" text starts moving from the bottom of the screen and their [[robots|robots]] cannot be controlled further. After a short time, the game is transferred to the [[score scene|score]] to display how many points they gained for what enemy type, regardless of the game result.