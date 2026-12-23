Keeps a picture on a palette: every pixel snaps to the nearest palette color, or the pixels that are off it are marked.

| | |
| --- | --- |
| Family | Pixel Art |
| Added in | [0.7.0](https://github.com/GustafMos/rsmps/releases/tag/v0.7.0) (2026-11-17) |
| Last updated | [0.90.0-beta.55](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.55) (2026-12-23) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image.
2. You can also wire a color list into Palette and a mask into Mask (optional).
3. Change Mode, Palette and Marker color in the panel until it looks right. Palette: Used when no palette is wired.
4. Its outputs are Image, Off palette and Colors: wire the ones you need into the nodes that use them.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## In more detail

Keeps a picture on a palette: every pixel snaps to the nearest palette color (measured in OKLab), or the pixels that are off the palette are painted magenta so you can find them, or nothing changes and the node only reports. The numbers say how much of the picture was off the palette and how many colors it uses. No dithering here: use Dither or Quantize for that. With a Palette node wired to several nodes (or Batch Palette) a whole set of sprites shares one palette.

## Settings

- **Mode**: Report only passes the picture through unchanged and counts exactly (a full read of the picture, cached). The other modes count a picture of at most 128 pixels on its longest side, which is exact for sprites up to that size and only read when a number output is used. Choices: Snap to palette; Highlight off-palette; Report only. Starts as Snap to palette.
- **Palette**: Used when no palette is wired. Choices: PICO-8; Game Boy DMG; Sweetie 16; Endesga 32; DawnBringer 16; CGA 16; Grayscale 16; 1-bit Ink; Grayscale 4; Arne 16; Commodore 64. Starts as PICO-8.
- **Marker color**: A color, starting at #ff00ff.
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
- [Palette](https://github.com/GustafMos/rsmps/wiki/Color-list-wire) _(optional)_: A list of colors.
- [Mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire) _(optional)_: A black and white picture that says where an effect applies (white = yes).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Off palette](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Colors](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Batch Palette](https://github.com/GustafMos/rsmps/wiki/Batch-Palette)
- [Palette](https://github.com/GustafMos/rsmps/wiki/Palette)
- [Quantize](https://github.com/GustafMos/rsmps/wiki/Quantize)
