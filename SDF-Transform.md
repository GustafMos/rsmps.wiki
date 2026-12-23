Moves, turns and scales everything that comes in as one piece. Use it to place a group of shapes like a single shape.

| | |
| --- | --- |
| Family | SDF Modelling |
| Added in | [0.47.0](https://github.com/GustafMos/rsmps/releases/tag/v0.47.0) (2026-11-27) |
| Last updated | [0.47.0](https://github.com/GustafMos/rsmps/releases/tag/v0.47.0) (2026-11-27) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a 3D shape into Shapes.
2. Change Move X, Move Y and Move Z in the panel until it does what you want. Move Y: Up is positive.
3. Use the Moved output: wire it into a node that takes a 3D shape.

## Needs to be wired

- **Shapes** _(needed)_: Wire a 3D shape here.

## Settings

- **Move X**: Starts at 0. Goes from -20 to 20.
- **Move Y**: Up is positive. Starts at 0. Goes from -20 to 20.
- **Move Z**: Away from the camera is positive. Starts at 0. Goes from -20 to 20.
- **Rotate X**: Starts at 0 degrees. Goes from -360 to 360.
- **Rotate Y**: Starts at 0 degrees. Goes from -360 to 360.
- **Rotate Z**: Starts at 0 degrees. Goes from -360 to 360.
- **Scale**: Starts at 1. Goes from 0.01 to 20.

## Wires in

- [Shapes](https://github.com/GustafMos/rsmps/wiki/3D-shape-SDF-wire) _(needed)_: A solid 3D shape made from math (it can be combined and carved).

## Wires out

- [Moved](https://github.com/GustafMos/rsmps/wiki/3D-shape-SDF-wire): A solid 3D shape made from math (it can be combined and carved).

## Connect next

- [SDF Modify](https://github.com/GustafMos/rsmps/wiki/SDF-Modify)
- [SDF Scene](https://github.com/GustafMos/rsmps/wiki/SDF-Scene)
- [SDF Shape](https://github.com/GustafMos/rsmps/wiki/SDF-Shape)
