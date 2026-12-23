Enlarges by a whole number with nearest-neighbor sampling, so pixel art stays perfectly crisp.

| | |
| --- | --- |
| Family | Pixel Art |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.90.0-beta.19](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.19) (2026-12-14) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image.
2. Change Mode, Factor and Target size in the panel until it looks right. Target size: Uses the largest whole factor that does not exceed this many pixels.
3. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## Settings

- **Mode**: Choices: Factor; Fit to height; Fit to width. Starts as Factor.
- **Factor**: Starts at 4. Goes from 1 to 256, whole numbers only.
- **Target size**: Uses the largest whole factor that does not exceed this many pixels. Starts at 1080. Goes from 1 to 32768, whole numbers only.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Pixel Cleanup](https://github.com/GustafMos/rsmps/wiki/Pixel-Cleanup)
- [Pixel Outline](https://github.com/GustafMos/rsmps/wiki/Pixel-Outline)
