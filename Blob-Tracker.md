Finds bright, dark or very colorful spots in the picture and gives you their boxes (regions).

| | |
| --- | --- |
| Family | Detect & Track |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.90.0-beta.24](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.24) (2026-12-15) |
| Used in | 2 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Picture to search.
2. Set Look for and Threshold until the spots you want are found (look at the Detected pixels output).
3. Wire Regions into Track, then into Effects On Regions or Region Overlay.

## Needs to be wired

- **Picture to search** _(needed)_: The picture to search for spots.

## In more detail

Finds bright, dark or vividly colored spots (stars, lights, highlights, shadows) and outputs them as regions. Wire the regions into Region Overlay to draw boxes on them, or Regions To Mask to apply any effect only there.

## Settings

- **Look for**: Choices: Bright spots; Dark spots; Vivid color spots. Starts as Bright spots.
- **Threshold**: Bright: how bright a pixel must be. Dark: how dark. Vivid: how saturated and bright. Starts at 0.8. Goes from 0 to 1.
- **Softness**: Width of the soft edge around the threshold. Starts at 0.05. Goes from 0 to 0.5.
- **Smooth first**: Blurs before measuring so noise does not create tiny regions. Starts at 1 pixels. Goes from 0 to 50.
- **Label**: Text, starting as "blob".
- **Smallest region**: Ignore regions whose box covers less than this percentage of the frame. Starts at 0.05 percent. Goes from 0 to 100.
- **Largest region**: Ignore regions whose box covers more than this percentage of the frame. Starts at 60 percent. Goes from 0 to 100.
- **Most regions**: Starts at 8. Goes from 1 to 64, whole numbers only.
- **Join distance**: Regions closer than this are joined. Regions whose gap is smaller than this (fraction of the frame size) become one. Starts at 0.02 of the picture size (0 to 1). Goes from 0 to 0.5.
- **Box padding**: Grow every box by this fraction of the frame size. Starts at 0.01 of the picture size (0 to 1). Goes from 0 to 0.5.
- **Order**: Choices: Best match first; Largest first; Left to right; Top to bottom. Starts as Best match first.

## Wires in

- [Picture to search](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).

## Wires out

- [Regions](https://github.com/GustafMos/rsmps/wiki/Regions-wire): Areas found in the picture (such as faces or objects), each with a box.
- [Detected pixels](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).

## Connect next

- [Tracker](https://github.com/GustafMos/rsmps/wiki/Tracker)
- [Effects On Regions](https://github.com/GustafMos/rsmps/wiki/Effects-On-Regions)
- [Region Overlay](https://github.com/GustafMos/rsmps/wiki/Region-Overlay)
- [Color Tracker](https://github.com/GustafMos/rsmps/wiki/Color-Tracker)

## See it working

These templates use it. Open one and press play.

- **Different effects on tracked regions** (template): Finds bright spots in your clip, follows them, and gives each one its own look: pixelated, inverted, and so on. Change Give effects to share them out another way.
- **Every thing its own look** (template): Colorful shapes drift across a dark picture and every one gets its own effect and a name tag, even as it moves. Swap the shapes for a camera or video to do it to real things.
