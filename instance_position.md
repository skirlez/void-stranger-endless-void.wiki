This page is about a [Branefuck](https://github.com/Skirlez/void-stranger-endless-void/wiki/Branefuck) function

## `instance_position`

Parameters:
```bf
[object index][y][x]
                  ^
```
This function returns a list of all the instances belonging to an object index at position (x, y).

Returns:
```bf
[ ][number_of_objects][first_instance][second_instance]...
 ^
```
### Branefuck node
Branefuck nodes are allowed to use this function, as while they are running, the objects from the last level node are still present.
Of course, if there's no level, i.e. if there's a Branefuck node after the Root node, this function won't be able to do much for you.