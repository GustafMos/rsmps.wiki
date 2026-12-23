A mask painted with brush strokes (edited by the brush tool). Optionally grows the strokes over similar colors in the image.

| | |
| --- | --- |
| Family | Mask |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. It already works on its own. To feed it, wire a picture into Image (size / grow guide).
2. Change Brush softness, Edge snap and Color tolerance in the panel until it does what you want. Edge snap: Needs an image. Expands the painted area over similar colors.
3. Use the Mask output: wire it into the Mask socket of an effect to limit where it works.

## Settings

- **Strokes**: [{ points: [[x,y]...] (0..1), radius (fraction of the short side), add: boolean }].
- **Brush softness**: Starts at 1 pixels. Goes from 0 to 200.
- **Edge snap**: Needs an image. Expands the painted area over similar colors. A switch, off to start with.
- **Color tolerance**: Starts at 0.1. Goes from 0.01 to 0.5.
- **Max reach**: Starts at 150 pixels. Goes from 1 to 1500.
- **Invert**: A switch, off to start with.

## Wires in

- [Image (size / grow guide)](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).

## Connect next

- [Color Range](https://github.com/GustafMos/rsmps/wiki/Color-Range)
- [Gradient Mask](https://github.com/GustafMos/rsmps/wiki/Gradient-Mask)
- [HSL Qualifier](https://github.com/GustafMos/rsmps/wiki/HSL-Qualifier)
