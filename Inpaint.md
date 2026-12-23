Removes the masked area and fills it by interpolating between the surrounding edge pixels (GPU push-pull with relaxation), then puts matching grain back so the fill is not plastic.

| | |
| --- | --- |
| Family | Composite |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image and a mask into Area to remove.
2. Change Grow mask, Seam feather and Smoothness in the panel until it looks right. Grow mask: Expands the mask first so halos and soft edges of the removed object are not smeared into the fill.
3. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.
- **Area to remove** _(needed)_: Wire a mask here.

## Settings

- **Grow mask**: Expands the mask first so halos and soft edges of the removed object are not smeared into the fill. Starts at 3 pixels. Goes from 0 to 200.
- **Seam feather**: Starts at 1.5 pixels. Goes from 0 to 100.
- **Smoothness**: Higher relaxes the fill towards a smooth interpolation of the edge pixels. Starts at 0.5. Goes from 0 to 1.
- **Texture**: Re-adds grain/noise copied from the surroundings. Starts at 0.7. Goes from 0 to 1.
- **Bias angle**: Starts at 0 degrees. Goes from -90 to 90.
- **Directional bias**: Stretches the fill along the angle (0 = horizontal) instead of spreading evenly. Starts at 0. Goes from 0 to 1.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [Area to remove](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire) _(needed)_: A black and white picture that says where an effect applies (white = yes).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Split Layers](https://github.com/GustafMos/rsmps/wiki/Split-Layers)
