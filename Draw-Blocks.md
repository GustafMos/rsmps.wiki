Shows your block world and your character on the screen.

| | |
| --- | --- |
| Family | Game |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.90.0-beta.46](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.46) (2026-12-22) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a Voxel World's Blocks and a Platformer's Position into this node. Wire the Platformer's Aim too to see the frame on the next block you would dig.
2. Merge its Image over a Gradient sky (Gradient is the background, this is the foreground).
3. Raise Zoom to see more blocks across, lower it to see closer.

## Needs to be wired

- **Blocks** _(needed)_: Wire a Voxel World's Blocks.
- **Player** _(needed)_: Wire a Platformer's Position: the camera follows it.

## In more detail

Draws a Voxel World as a side view that follows your character: grass, dirt, stone, caves, glowing crystals, and the little character with a frame on the block you would dig. The sky is see-through, so merge it over a Gradient.

## Settings

- **Zoom**: How many blocks fit across the screen. Starts at 20. Goes from 6 to 80.
- **Show aim frame**: A frame on the block a dig or build would hit. A switch, on to start with.
- **Character color**: A color, starting at #ff6b8c.
- **Crystals sparkle**: A switch, on to start with.

## Wires in

- [Blocks](https://github.com/GustafMos/rsmps/wiki/Block-world-wire) _(optional)_: A 2D block world you can dig and build in.
- [Player](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire) _(optional)_: Three numbers (x, y, z), such as a position or a direction in 3D.
- [Aim](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire) _(optional)_: Three numbers (x, y, z), such as a position or a direction in 3D.

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Voxel World](https://github.com/GustafMos/rsmps/wiki/Voxel-World)
- [Platformer](https://github.com/GustafMos/rsmps/wiki/Platformer)

## See it working

These templates use it. Open one and press play.

- **Burrow** (template): A dig-and-build side view: walk the hills, dig down into caves for glowing crystals, and build steps back up.
