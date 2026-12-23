Calculate with vectors (three numbers on one wire): add, subtract, scale, mix, normalize, cross and dot product, length, distance and rotation around an axis. Gives a vector and a number.

| | |
| --- | --- |
| Family | Math & Utility |
| Added in | [0.29.0](https://github.com/GustafMos/rsmps/releases/tag/v0.29.0) (2026-11-26) |
| Last updated | [0.29.0](https://github.com/GustafMos/rsmps/releases/tag/v0.29.0) (2026-11-26) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. It already works on its own. To feed it, wire three numbers into A.
2. Change Operation, Number and Angle in the panel until it does what you want. Number: Scale: what A is multiplied by. Mix: 0 = A, 1 = B.
3. Its outputs are Vector and Number: wire the ones you need into the nodes that use them.

## Settings

- **Operation**: Choices: Add A + B; Subtract A − B; Multiply A × B; Scale A by number; Mix A to B; Normalize A; Cross product; Rotate A around B; Length of A; Distance A to B; Dot product. Starts as Add A + B.
- **Number**: Scale: what A is multiplied by. Mix: 0 = A, 1 = B. Starts at 1. At least -1000000.
- **Angle**: Starts at 0 degrees. At least -1000000.

## Wires in

- [A](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire) _(optional)_: Three numbers (x, y, z), such as a position or a direction in 3D.
- [B](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire) _(optional)_: Three numbers (x, y, z), such as a position or a direction in 3D.

## Wires out

- [Vector](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Number](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Math](https://github.com/GustafMos/rsmps/wiki/Math)
- [Remap](https://github.com/GustafMos/rsmps/wiki/Remap)
- [Combine XYZ](https://github.com/GustafMos/rsmps/wiki/Combine-XYZ)
