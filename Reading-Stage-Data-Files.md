The page is dedicated to explain how stages are read to let the player select one of them.

## General information
All the stage data files are stored in the "**Resources**" directory in the project. The system reading these files looks for [JSON](https://en.wikipedia.org/wiki/JSON) file extension and this process is initiated on start of the [[stage selection scene|stage-selection]].

### Data structure
To make a stage properly working, a file should contain the two specific properties:
1. "**tileIndexes**",
2. "**enemyTypes**".

#### tileIndexes
The "tileIndexes" property is an array with 26x26 integer values (the size is adjusted for the playing area on the [[stage scene|stage]]). These values indicate index meaning what tile must be placed in specific cell (see the "[[Building Stage Layout|building-stage-layout]]" page for more information).

#### enemyTypes
The "enemyTypes" property is also an array for determining a "queue" of enemies to spawn. Stored values have to represent a type of a string wherein an integer value must be placed.

An integer means index for the manager responsible for reading data about enemies to spawn. When a string has the "B" prefix, it means that this enemy has a [[bonus to spawn|spawning-bonuses]] (it will be "glowing" itself when spawned).