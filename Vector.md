Three numbers (X, Y, Z) on one wire: a position, a rotation, a scale. One wire into a vector socket sets all three settings at once.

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
- **Multiply all by**: Scales X, Y and Z together. Wire a number here to fade or animate the whole vector. Starts at 1. At least -1000000.

## Wires in

Nothing goes in: this node makes its result by itself.

## Wires out

- [Vector](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.

## Connect next

- [Combine XYZ](https://github.com/GustafMos/rsmps/wiki/Combine-XYZ)
- [Separate XYZ](https://github.com/GustafMos/rsmps/wiki/Separate-XYZ)
- [Vector Math](https://github.com/GustafMos/rsmps/wiki/Vector-Math)
