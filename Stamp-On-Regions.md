Sticks a picture (an emoji, a logo, a flare) onto every region.

| | |
| --- | --- |
| Family | Detect & Track |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.57.0](https://github.com/GustafMos/rsmps/releases/tag/v0.57.0) (2026-11-27) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire your picture into Picture.
2. Wire regions into Regions (boxes).
3. Wire the sticker picture into Sprites (stickers). Wire several to give different things different stickers.

## Needs to be wired

- **Picture** _(needed)_: The picture to stick things onto.
- **Regions (boxes)** _(needed)_: Where to stick them.
- **Sprites (stickers)** _(needed)_: The sticker pictures. Nothing is drawn without one.

## In more detail

Places a sprite (an image, flare, emoji, logo...) on every region. Fit it to each box or give it a fixed size, rotate it, and wire several images into Sprites to give different objects different pictures.

## Settings

- **Size**: Choices: Fit to each box; Fixed size. Starts as Fit to each box.
- **Scale**: Multiplies the fitted size (or the fixed size). Starts at 1. Goes from 0.05 to 10.
- **Height**: Starts at 64 pixels. Goes from 1 to 2000.
- **Place at**: Choices: Center of the box; On top of the box; Below the box. Starts as Center of the box.
- **Nudge**: Two numbers, starting at 0 and 0 of the picture size (0 to 1). Each goes from -1 to 1.
- **Rotation**: Starts at 0 degrees. Goes from -360 to 360.
- **Opacity**: Starts at 1. Goes from 0 to 1.
- **Which sprite**: With several sprites wired in, how each region picks one. Choices: Always the first sprite; By region id; By position in the list. Starts as By region id.

## Wires in

- [Picture](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [Regions (boxes)](https://github.com/GustafMos/rsmps/wiki/Regions-wire) _(needed)_: Areas found in the picture (such as faces or objects), each with a box.
- [Sprites (stickers)](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video). Takes several wires.

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Tracker](https://github.com/GustafMos/rsmps/wiki/Tracker)
- [Detect Motion](https://github.com/GustafMos/rsmps/wiki/Detect-Motion)
- [Region Overlay](https://github.com/GustafMos/rsmps/wiki/Region-Overlay)
