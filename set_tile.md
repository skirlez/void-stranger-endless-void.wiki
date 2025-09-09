This page is about a [Branefuck](https://github.com/Skirlez/void-stranger-endless-void/wiki/Branefuck) function

## `instance_position`

Parameters:
```bf
[tile index][y][x]
                ^
```
This function will create the tile with the given tile index at a given location, removing any tile previously there.

### Tile indices
TODO

Check [ev_branefuck_commands](https://github.com/skirlez/void-stranger-endless-void/blob/main/scripts/ev_branefuck_commands/ev_branefuck_commands.gml) for now.

`global.branefuck_command_tiles` is the map between tile indices and their definitions.

Returns:
```
None
```