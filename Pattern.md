Checkerboard, stripes, grid, dots, hexagons or bricks in two colors. Can scroll in a perfect loop.

| | |
| --- | --- |
| Family | Generate |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.71.0](https://github.com/GustafMos/rsmps/releases/tag/v0.71.0) (2026-12-01) |
| Used in | 9 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. It already works on its own. To feed it, wire a picture into Size from.
2. Change Pattern, Cell size and Background color in the panel until it looks right.
3. Use the Image output: wire it into the next effect, or into Output to see the result.

## Settings

- **Pattern**: Choices: Checkerboard; Stripes; Grid; Dots; Hexagons; Bricks. Starts as Checkerboard.
- **Cell size**: Square size for the checkerboard; repeat distance for the others. Wire Pixelate's Pixel size in, or pick it under Same pixel size as..., so the squares match the art pixels (counted from the top left; keep Angle at 0 and the scroll at 0). Starts at 64 pixels. Goes from 2 to 2000.
- **Background color**: A color, starting at #1f2133.
- **Pattern color**: A color, starting at #f2bf4d.
- **Line width**: Thickness of stripes, grid, hex and mortar lines. For dots it is the dot radius. Starts at 6 pixels. Goes from 0 to 500.
- **Angle**: Starts at 0 degrees. Goes from -180 to 180.
- **Scroll X**: Repeats per loop (whole, so it loops exactly) or per second. 0 = still. Starts at 0 cycles per loop, or per second (the unit button). Goes from -16 to 16, whole numbers only.
- **Scroll Y**: Repeats per loop (whole, so it loops exactly) or per second. 0 = still. Starts at 0 cycles per loop, or per second (the unit button). Goes from -16 to 16, whole numbers only.

## Wires in

- [Size from](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Reaction Diffusion](https://github.com/GustafMos/rsmps/wiki/Reaction-Diffusion)
- [Hypercube](https://github.com/GustafMos/rsmps/wiki/Hypercube)
- [Mandelbulb](https://github.com/GustafMos/rsmps/wiki/Mandelbulb)

## See it working

These templates use it. Open one and press play.

- **Build your own glitch** (template): A glitch made from small parts: split the colors, tear rows, pixelate patches, and let random bursts switch it on and off. Follow the numbers 1 to 5.
- **Tear a picture** (template): A picture is ripped from the top like a page, with a ragged, light paper edge. Swap the pattern for your own picture, or change How it tears and Toughness on Tear Apart.
- **Cut with a custom transition** (template): Two clips on a Media Timeline with an iris transition on the cut, built in its own frame. Put your clips in place of the two pictures.
