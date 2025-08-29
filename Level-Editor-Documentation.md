This page exists for general documentation of the level editor.

Every level has two layers: Tiles and objects.

- Tiles are things like floors, walls and chests.
- Objects are things like enemies, statues, and the player.

There's no real rules for what layer a game object is assigned to, except the general guideline that objects are above the tiles.

<img width="896" height="576" alt="The Endless Void level editor in its default configuration. The level display is seen bottom right, tools to manipulate it are on the left, and object selection at the top." src="https://github.com/user-attachments/assets/63597e6c-6d30-4993-a3fd-a2371a48ab7d" />

## Tile/Object layer chooser
<img width="166" height="172" alt="The Tile/Object layer chooser icon" src="https://github.com/user-attachments/assets/fc6cba12-affe-45f0-ba4d-cdba6d3230b1" />

This icon switches between editing the tile layer and the object layer. Using it will also change the selection at the top of the UI to things you can place in the current layer.

**Hotkey: Shift**


## Placing Tiles/Objects
You can place tiles or objects by simply choosing any from the top of the UI, and clicking on the level display.
Additionally, right-clicking on the level display will allow you to place multiple of the tile or object at the same time.

The player object is unique in that it can only be placed once.
<img alt="A gif showcasing placing the player object" src="https://github.com/user-attachments/assets/ecb5061d-1e09-43ea-bba4-89719536b4de" />


## Eraser
You can remove tiles or objects by selecting the eraser and clicking on the level display. The eraser will only remove elements from the current layer.
Right-clicking on the level display will allow you to erase multiple elements at once.
If you are on the object layer, and your selection only contains tiles, you will be automatically moved to the tile layer.

**Hotkey: E**

## Picker
Like a color picker, you can pick tiles or objects with this tool by clicking on one in the level display. It will then get selected.
The picker disregards the current layer when left-clicking. It will always pick from the topmost layer.

Right-clicking on the level display will allow you to hold a region of the level, and copy it to a different place.
Like the eraser, if you are on the object layer, and your selection only contains tiles, you will be automatically moved to the tile layer.

**Hotkey: Middle Mouse**

## Plucker
Exactly like the picker, but it deletes any tiles or objects it operates on. So it is useful for moving tiles or objects.

**Hotkey: W**

## Undo
Undos the last action taken. Goes back up to the last 250 actions.

**Hotkey: CTRL+Z**

## Trash
I have no idea what this one does. You should check and see.


