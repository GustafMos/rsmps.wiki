Makes a character that runs along the blocks, jumps, and falls when the ground is gone (or dug away).

| | |
| --- | --- |
| Family | Game |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.90.0-beta.25](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.25) (2026-12-15) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a Voxel World's Blocks into this node.
2. Wire a Gamepad's Steer into Walk and its Button A into Jump. Wire its Gas into Look so pointing the stick down aims below you.
3. Wire Position into a Draw Blocks. To dig and build, send Aim through a Previous Value (Position) into the Voxel World.

## Needs to be wired

- **Blocks** _(needed)_: Wire a Voxel World's Blocks: the ground to stand on.

## In more detail

A character that walks, falls and jumps on your Voxel World. Wire the Blocks, then Walk and Jump from a Gamepad. Its Position tells the camera where it is and its Aim says which block a dig or build would hit.

## Settings

- **Speed**: How fast it walks, in blocks per second. Starts at 7. Goes from 1 to 30.
- **Jump height**: How many blocks high a jump goes. Over 2 climbs a two-block wall. Starts at 2.6. Goes from 0.5 to 8.
- **Gravity**: How hard it falls. Lower is floaty. Starts at 40. Goes from 5 to 120.
- **Start column**: Where it appears, counted from the left edge of the world. It lands on the ground there. Starts at 128. Goes from 1 to 254, whole numbers only.
- **Advanced outputs**: Shows Facing and On ground on the node. A switch, off to start with.

## Wires in

- [Blocks](https://github.com/GustafMos/rsmps/wiki/Block-world-wire) _(optional)_: A 2D block world you can dig and build in.
- [Walk](https://github.com/GustafMos/rsmps/wiki/Number-wire) _(optional)_: A single number.
- [Jump](https://github.com/GustafMos/rsmps/wiki/Number-wire) _(optional)_: A single number.
- [Look](https://github.com/GustafMos/rsmps/wiki/Number-wire) _(optional)_: A single number.

## Wires out

- [Position](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Aim](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Facing](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [On ground](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Voxel World](https://github.com/GustafMos/rsmps/wiki/Voxel-World)
- [Draw Blocks](https://github.com/GustafMos/rsmps/wiki/Draw-Blocks)
- [Gamepad](https://github.com/GustafMos/rsmps/wiki/Gamepad)
- [Previous Value](https://github.com/GustafMos/rsmps/wiki/Previous-Value)

## See it working

These templates use it. Open one and press play.

- **Burrow** (template): A dig-and-build side view: walk the hills, dig down into caves for glowing crystals, and build steps back up.
