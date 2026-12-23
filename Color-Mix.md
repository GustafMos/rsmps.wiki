Blend between two colors. Wire a number into Factor to fade over time.

| | |
| --- | --- |
| Family | Math & Utility |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it. It needs no wires: it makes a color by itself.
2. Change Color A, Color B and Factor in the panel until it does what you want. Factor: 0 = A, 1 = B.
3. Use the Color output: wire it into a node that takes a color.

## Settings

- **Color A**: A color, starting at #000000.
- **Color B**: A color, starting at #ffffff.
- **Factor**: 0 = A, 1 = B. Starts at 0.5. Goes from 0 to 1.
- **Blend in**: Choices: Perceptual; Plain RGB; Light-accurate. Starts as Perceptual.

## Wires in

Nothing goes in: this node makes its result by itself.

## Wires out

- [Color](https://github.com/GustafMos/rsmps/wiki/Color-wire): One color.

## Connect next

- [Color Keyframes](https://github.com/GustafMos/rsmps/wiki/Color-Keyframes)
- [Vector Math](https://github.com/GustafMos/rsmps/wiki/Vector-Math)
- [Combine Color](https://github.com/GustafMos/rsmps/wiki/Combine-Color)
