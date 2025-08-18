This page contains information about placing [[tiles|tiles]] on the map by retrieved data from the current [[stage|stage]].

## General information
<img align="right" src="https://github.com/user-attachments/assets/373bc5bb-f610-488c-b560-a0f276a50db8" />

Stage layouts consist of **26x26** [[tiles|tiles]]. The manager responsible for creating tiles takes integer values from the data and places correct prefab if this value fits between range of tile prefabs. Stage is built in columns and the procedure always start from the top-left corner.

The data describing how the stage layout should look like **is a JSON file of the current stage which contains an array of integers** (see the "[[Reading Stage Data Files |reading-stage-data-files]]" page for more information).

### Tile prefabs
The following table presents **tile prefabs assigned to corresponding value adjusted to indexed notation** (starting from zero):
Index | Tile type |
| :---: | :---: |
| 0 | Bricks |
| 1 | Metal |
| 2 | Grid |
| 3 | Slippery Floor |
| 4 | Toxic Waste |

All values exceeding the range of this table, **are ignored**.

### Taken areas
During building a stage layout, all areas considered as taken (prohibited), **are ignored**. These areas include:
* [[Spawners|spawners]],
* [[Nuke|nuke]] (along with its area around).