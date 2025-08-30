This page exists for general documentation of the pack editor.

The pack editor allows you to connect several "nodes" together. There are 12 node types, and by combining them you can make a level pack.

<img alt="The pack editor in its initial state. On the top are a set of tools, and below them is a canvas, with 4 connected nodes on it." src="https://github.com/user-attachments/assets/f20fdd2c-728d-415e-a13d-ef334ef43b77" />


# Tools and Operations

## Looking around
You can look around by clicking the background and dragging.
You can also use middle mouse, which will work regardless of what your mouse is on.

## Moving nodes
You can move nodes by left-clicking them and dragging.

## Connecting nodes
You can connect nodes by right-clicking, dragging the connection to a second node, and releasing.

Not all nodes can be connected - you can see the Nodes section for more information on this

## Adding more nodes
You can add more nodes by pressing the plus-shaped button at the top. This will open a window where you can choose any node by clicking on it.

(**Hotkey: A**)

You can add level nodes by pressing the top leftmost icon. It will present you with all the levels you have saved locally. You can import any of them into the pack by left clicking.

Remember, once you put a level in a pack, it is not "linked" to the original anymore, and any changes made to one are not reflected in the other; they become totally separate.

## Judge Hammer
The Judge Hammer allows you to destroy nodes and remove connections.
Clicking on a node will bring out several X-shaped buttons - Each corresponding to a connection, and one corresponding to destroying the node.

**Hotkey: W**

## Wrench
The Wrench allows you to configure nodes.

**Hotkey: S**

## Swapper Tool
The Swapper tool allows you to swap two nodes and their connections.

**Hotkey: D**

## Play tool
The Play tool allows you to playtest your pack, starting from any node.
Clicking it will bring up a menu with selectable burdens, in case you want to playtest with them. Then, to start the playtest, simply click on the node to start from.

To stop the playtest, leave like you would leave any level (Either by hovering the mouse in the top left, and pressing the button that appears - or pressing backspace)

## Settings Gear
Allows you to set the pack's name, description, and **password brand**.

The password brand is an anti-datamining measure of sorts - Players who obtain your pack must input this brand to view it in the pack editor.
Of course, since it is stored in the pack, and thus on the player's computer (and since this project is open-source), there are many ways to circumvent it. But its job is to be an annoying enough hindrance so most people won't bother. If it didn't exist, the edit button would be a very accessible "find the solution to every meta puzzle in the pack" button.

## Void Radio
\*Jukebox Statue Vinyl Scratch Sound\* <br>
YOU'RE NOW LISTENING TO <br>
\*Lightning Bolt Sound\* <br>
232.3 <br>
\*Mon Statue Glitter Sound\* <br>
VOID RADIO FM <br>
\*Add Statue Explosion\* <br>
WHERE WE PLAY NOTHING BUT VOID, VOID, AND MORE VOID <br>
\*Erasure Helmet Shattering Sound\* <br>
\*DIS Siren\* <br>
THIS AIN'T YOUR PRIMEVAL FIGHTER'S STATION <br>
\*MESSISSÄ starts playing\* <br>

# Nodes
<img alt="image" src="https://github.com/user-attachments/assets/c9dd0893-525c-4e36-b0d5-8d2b6fea839f" />


## Root node
The node the pack will start from. It cannot be connected to.
You can use the wrench to configure whether or not the pack should start with the player falling down.

## Redirect node
The most basic node. It does nothing and can be connected to one other node. It can be used for organization.

## Comment node
Cannot be connected to and from - this node just allows you to write a comment using the wrench tool.

## Thumbnail node
This node defines the level thumbnail. The first level connected to it will be the level that is displayed in the preview. (That level does not have to be accessible in the pack!)

This node cannot be connected to, and only one of it can exist in the pack.


## Random node
You can connect this node to several other nodes, and this node will simply take you to a random one from those connections.

## Branefuck node
More information on the [Branefuck page](https://github.com/skirlez/void-stranger-endless-void/wiki/Branefuck)

## Music node
Levels have no music property in packs. Instead, you use the music node.
When passing through this node, the selected track (which can be set using the wrench) will begin to play.

The Music node is special, because it is one of two nodes that has an effect on the pack even when you aren't passing through it.
When you use a Bee statue with locusts, or warp by changing the Brane count in the UI, Endless Void will determine what music to play by traversing the pack backwards:
- If it encounters two paths backwards while going back, it will stop looking, and no music will play.
- If it encounters a music node as the only path - or one of the paths backwards is a music node - it will begin to play that music node's music.

## Brand node
The Brand node allows you to define which brands are carvable in the pack. You can change the brand using the wrench tool. It cannot be connected to.

The Brand node is special, because it is one of two nodes that has an effect on the pack even when you aren't passing through it.
If a brand node exists anywhere in the pack, it will be possible for the player to carve that brand in a valid brand room, like the Void Lord brands in the vanilla game. If the player falls into the void after carving one of the user defined brands, they will be taken to wherever the Brand node connects.

For a level to be a valid brand room, it must have a 6x6 playable area with walls surrounding it.
You can validate that the level is a valid brand room by using the wrench on it. It will be written in plain text.

## Out of Bounds node
If the player warps to a Brane count that doesn't exist in the pack, via UI manipulation or Bee Statue shenanigans... They will be taken to this node. (If it doesn't exist, EV will take them to the root node).

This node cannot be connected to, and only one of it can exist.

## Palette node
Changes the current palette. The palette that is chosen can be configured using the wrench tool. Note that this palette update is local to the pack (reverts once the player exits the pack) and overridable (can be changed in settings).

This node can be connected to one other node. 

## End Node
This node ends the pack and brings the player to a results page. It cannot connect to any other node.
