# Stage
> Accessible from: [[Stage Selection|stage-selection]], [[Score|score]]

The stage scene is dedicated to the gameplay. It starts from spawning robots, both hostile and player. Enemies move forward and change direction when they detect any collision like tiles blocking the way. They also collide with each other. Every robot can move around the stage board and fire bullets to destroy obstacles and other entities. From time to time a special enemy spawns which "glows" and a bonus appears when it receives a hit. Click [[here|game-rules]] for more information about the game rules.

![Stage](https://github.com/JasonNumberThirteen/UnityRumbleInTheFactory/blob/main/Screenshots/Stage.png?raw=true)

The [Heads-Up Display](https://en.wikipedia.org/wiki/HUD_(video_gaming) "HUD (video gaming) - Wikipedia") placed to the right side of the screen shows remaining enemies to spawn (the black icons), left lives (the yellow robot miniature with a counter) and current stage number (the flag sprite with a counter).

The game ends when the player dies and has no lives left, the nuke is destroyed or defeated all enemies and there are no more to spawn. When the player loses, the red "Game Over" text starts moving from the bottom of the screen and their robots cannot be controlled further. After a short time, the game is transferred to the [[score scene|score]] to display how many points they gained for what enemy type, regardless of the game result.