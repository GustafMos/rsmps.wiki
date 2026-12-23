Cuts the picture into squares, hexagons, irregular cells or rings, and makes every region its own kaleidoscope. From a wall of identical jewels to a readable picture broken into facets.

| | |
| --- | --- |
| Family | Transform |
| Added in | [0.15.0](https://github.com/GustafMos/rsmps/releases/tag/v0.15.0) (2026-11-19) |
| Last updated | [0.15.0](https://github.com/GustafMos/rsmps/releases/tag/v0.15.0) (2026-11-19) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image.
2. Change Regions, Region size and Mirrors in the panel until it looks right. Region size: Share of the picture height.
3. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## Settings

- **Regions**: Choices: Squares; Hexagons; Irregular cells; Rings. Starts as Hexagons.
- **Region size**: Share of the picture height. Starts at 0.2. Goes from 0.02 to 1.
- **Mirrors**: Mirrored wedges inside every region. 0 = no kaleidoscope, the regions only turn. Starts at 6. Goes from 0 to 24, whole numbers only.
- **Each region shows**: Its own place keeps the picture readable. The same spot repeats one kaleidoscope everywhere. Choices: Its own place; The same spot. Starts as Its own place.
- **Spot**: Two numbers, starting at 0.5 and 0.5 of the picture size (0 to 1). Each goes from 0 to 1.
- **Zoom**: How much of the picture each region shows. Below 1 shows more. Starts at 1. Goes from 0.1 to 8.
- **Turn**: Starts at 0 degrees. Goes from -180 to 180.
- **Random turn**: Every region is turned by a different amount. Starts at 0. Goes from 0 to 1.
- **Spin**: Whole turns per loop. 0 = still. Starts at 1. Goes from -8 to 8, whole numbers only.
- **Counter-spin**: Neighbouring regions spin opposite ways. A switch, on to start with.
- **Dark edges**: Darkens every region toward its rim, like facets. Starts at 0.15. Goes from 0 to 1.
- **Red**: A switch, on to start with.
- **Green**: A switch, on to start with.
- **Blue**: A switch, on to start with.
- **Alpha**: A switch, on to start with.
- **Brightness from**: 0 to 1 = everything. 0 to 0.3 = only the shadows. 0.7 to 1 = only the highlights. Starts at 0. Goes from 0 to 1.
- **Brightness to**: 0 to 1 = everything. 0 to 0.3 = only the shadows. Starts at 1. Goes from 0 to 1.
- **Softness**: How gently the edge of the brightness range fades. Starts at 0.05. Goes from 0 to 0.5.
- **Invert**: Flip what is affected: the brightness range and the mask. A switch, off to start with.
- **Mix**: Starts at 1. Goes from 0 to 1.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [Mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire) _(optional)_: A black and white picture that says where an effect applies (white = yes).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Fractal Mirror](https://github.com/GustafMos/rsmps/wiki/Fractal-Mirror)
- [Hyperbolic Tiling](https://github.com/GustafMos/rsmps/wiki/Hyperbolic-Tiling)
- [Kaleidoscope](https://github.com/GustafMos/rsmps/wiki/Kaleidoscope)
