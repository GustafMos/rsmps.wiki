Provides a color palette: a built-in one, your own, or colors extracted from an image.

| | |
| --- | --- |
| Family | Pixel Art |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.80.0-beta.1](https://github.com/GustafMos/rsmps/releases/tag/v0.80.0-beta.1) (2026-12-07) |
| Used in | 2 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. It already works on its own. To feed it, wire a picture into Image (for extract).
2. Change Source, Palette and Colors in the panel until it does what you want.
3. Use the Palette output: wire it into a node that takes a color list.

## Settings

- **Source**: Choices: Built-in; Custom; Extract from image. Starts as Built-in.
- **Palette**: Choices: PICO-8; Game Boy DMG; Sweetie 16; Endesga 32; DawnBringer 16; CGA 16; Grayscale 16; 1-bit Ink; Grayscale 4; Arne 16; Commodore 64. Starts as PICO-8.
- **Colors**: A list of colors (4 to start with).
- **Color count**: Starts at 16. Goes from 2 to 256, whole numbers only.
- **Method**: Choices: K-means; Median cut. Starts as K-means.
- **Sample at**: The palette is extracted once from the input at this time and stays fixed for the whole clip. Starts at 0 seconds. Goes from 0 to 3600.
- **Every frame**: Re-extract the palette every frame. Uses the CPU on every frame and the palette may flicker. Leave off for a stable, cached palette. A switch, off to start with.
- **Order**: Choices: As defined; By lightness; By hue. Starts as As defined.

## Wires in

- [Image (for extract)](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Palette](https://github.com/GustafMos/rsmps/wiki/Color-list-wire): A list of colors.

## Connect next

- [Batch Palette](https://github.com/GustafMos/rsmps/wiki/Batch-Palette)
- [Palette Lock](https://github.com/GustafMos/rsmps/wiki/Palette-Lock)
- [Dither](https://github.com/GustafMos/rsmps/wiki/Dither)

## See it working

These templates use it. Open one and press play.

- **Pixel art on a CRT** (template): Your pixel art or clip, cleaned and shown on a curved arcade monitor.
