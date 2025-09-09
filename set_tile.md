This page is about a [Branefuck](https://github.com/Skirlez/void-stranger-endless-void/wiki/Branefuck) function

## `set_tile`

Parameters:
```bf
[tile_index][cell_y][cell_x]
                        ^
```
This function will create the tile matching the given tile index at a given location, removing any tile previously there.

### Tile indices
TODO

Check [ev_branefuck_commands](https://github.com/skirlez/void-stranger-endless-void/blob/main/scripts/ev_branefuck_commands/ev_branefuck_commands.gml) for now.

`global.branefuck_command_tiles` is the map between tile indices and their definitions.

Returns:
```
None
```