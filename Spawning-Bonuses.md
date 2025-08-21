This page explains how spawning [[bonuses|bonuses]] works in the game.

## General information
[[Bonuses|bonuses]] come from damaging (or defeating) [[enemy robots|robots]] which have **special "glow" effect** on themselves. At this point, the manager responsible for spawning bonuses starts spawning a random prefab in random location, however it is adjusted in such a way that **allows the player to collect it everytime** regardless of the layout of the map.

All the [[bonuses|bonuses]] have the same chance to spawn (1/N). After randomising a bonus prefab, an attached component to it starts looking for random (**but still walkable**) location to avoid loss of chance for getting it by any of the players.

## Randomising position
Setting random position is done by the specific component and works recursively i.e. **the component constantly randomises position until it is acceptable**.

The "acceptable" state is understood as **collectable by the player** (there is a path from the bonus to the nearest alive player, so it excludes [[metal and toxic waste tiles|tiles]] along with small 1x1 gaps) and there is no game object overlapping with [[a bonus|bonuses]] which belongs to the following types of objects:
* [[Nuke|nuke]] (along with its area around),
* [[Bonus|bonuses]],
* [[Robot|robots]],
* [[Spawner|spawners]].