# Stage Selection
> Accessible from: [[Main Menu|main-menu]]

The stage selection scene is displayed after selecting one of the game modes in the [[main menu scene|main-menu]] wherein the player can select which stage would like to begin the game from. It has only two texts: one for the currently selected stage to start and the message when no stages have been found by the component responsible for loading stage data.

![Stage Selection](https://github.com/JasonNumberThirteen/UnityRumbleInTheFactory/blob/main/Screenshots/StageSelection.png?raw=true)

Depending on finding any stage data, different cases occur.

## Case #1: Found any stage
If the stage loader will find any stage data file, then the player can choose what stage would like to start the game from. The stage counter indicates what number currently is. Amount of detected stages determines the range for the stage number from the first to the last stage, so it will never go out of range and cause any error.

After pressing Enter key, the player selects the stage with the shown number, they are transferred to the [[stage scene|stage]] and the game is started. When the player presses Esc, the game returns to the [[main menu|main-menu]].

## Case #2: Found no stages at all
If the stage loader will not be able to locate any file with stage data, the stage counter is replaced with the message meaning that the player cannot select any stage due to lack of them. Then, the only thing the player can do is to press Esc key to go back to the [[main menu|main-menu]].