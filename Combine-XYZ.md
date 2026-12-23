Bundle three numbers into one vector wire. Wire it into the vector socket of a position, rotation or any other X / Y / Z group of settings instead of dragging three wires.

| | |
| --- | --- |
| Family | Math & Utility |
| Added in | [0.29.0](https://github.com/GustafMos/rsmps/releases/tag/v0.29.0) (2026-11-26) |
| Last updated | [0.29.0](https://github.com/GustafMos/rsmps/releases/tag/v0.29.0) (2026-11-26) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it. It needs no wires: it makes three numbers by itself.
2. Change X, Y and Z in the panel until it does what you want.
3. Use the Vector output: wire it into a node that takes three numbers.

## Settings

- **X**: Starts at 0. At least -1000000.
- **Y**: Starts at 0. At least -1000000.
- **Z**: Starts at 0. At least -1000000.

## Wires in

Nothing goes in: this node makes its result by itself.

## Wires out

- [Vector](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.

## Connect next

- [Vector](https://github.com/GustafMos/rsmps/wiki/Vector)
- [Combine Color](https://github.com/GustafMos/rsmps/wiki/Combine-Color)
- [Separate XYZ](https://github.com/GustafMos/rsmps/wiki/Separate-XYZ)
