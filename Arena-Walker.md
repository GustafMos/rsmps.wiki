Moves your hero around a top-down field with the stick or arrow keys.

| | |
| --- | --- |
| Family | Game |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.90.0-beta.25](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.25) (2026-12-15) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a Gamepad's Steer into Left / right and its Gas into Up / down.
2. Wire Position into a Horde (Chase this), an Auto Attack (From) and a Draw Arena (Hero).
3. To make the hero stop when the game is over, wire a Health's Dead through a Previous Value into Slow down.

## Needs to be wired

- **Left / right** _(needed)_: Wire a Gamepad's Steer: left and right.
- **Up / down** _(needed)_: Wire a Gamepad's Gas: up and down.

## In more detail

A hero that walks around a big open field, seen from above. Wire a Gamepad into it and it moves where the stick points. It stops at the edge of the field. Its Position tells Horde where to chase and Draw Arena where to look.

## Settings

- **Speed**: How fast the hero walks, in steps per second. Starts at 6. Goes from 1 to 20.
- **Field size**: How far from the middle the hero can walk, in steps. Starts at 60. Goes from 10 to 300.
- **Advanced outputs**: Shows Facing on the node. A switch, off to start with.

## Wires in

- [Left / right](https://github.com/GustafMos/rsmps/wiki/Number-wire) _(optional)_: A single number.
- [Up / down](https://github.com/GustafMos/rsmps/wiki/Number-wire) _(optional)_: A single number.
- [Slow down](https://github.com/GustafMos/rsmps/wiki/Number-wire) _(optional)_: A single number.

## Wires out

- [Position](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Facing](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Gamepad](https://github.com/GustafMos/rsmps/wiki/Gamepad)
- [Horde](https://github.com/GustafMos/rsmps/wiki/Horde)
- [Draw Arena](https://github.com/GustafMos/rsmps/wiki/Draw-Arena)
- [Health](https://github.com/GustafMos/rsmps/wiki/Health)

## See it working

These templates use it. Open one and press play.

- **Swarm Night** (template): Survive the swarm: walk a dark glowing field while waves of enemies close in, your weapon fires by itself, and gems you collect make you stronger.
