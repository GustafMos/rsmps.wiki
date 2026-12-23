Turns every separate white area of a mask into a region (a box you can track and decorate).

| | |
| --- | --- |
| Family | Detect & Track |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.90.0-beta.24](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.24) (2026-12-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire any mask into Mask (white parts): a subject cut-out, a color key, a painted mask.
2. Wire Regions into Track, then into Effects On Regions or Region Overlay.

## Needs to be wired

- **Mask (white parts)** _(needed)_: The mask whose white areas become regions.

## In more detail

Turns any mask into regions: every separate white island becomes a region with a box. This makes every mask node (subject, color key, painted mask...) a detector you can track and decorate.

## Settings

- **Threshold**: Mask values above this count as inside. Starts at 0.5. Goes from 0.01 to 0.99.
- **Label**: Text, starting as "mask".
- **Smallest region**: Ignore regions whose box covers less than this percentage of the frame. Starts at 0.05 percent. Goes from 0 to 100.
- **Largest region**: Ignore regions whose box covers more than this percentage of the frame. Starts at 60 percent. Goes from 0 to 100.
- **Most regions**: Starts at 8. Goes from 1 to 64, whole numbers only.
- **Join distance**: Regions closer than this are joined. Regions whose gap is smaller than this (fraction of the frame size) become one. Starts at 0.02 of the picture size (0 to 1). Goes from 0 to 0.5.
- **Box padding**: Grow every box by this fraction of the frame size. Starts at 0.01 of the picture size (0 to 1). Goes from 0 to 0.5.
- **Order**: Choices: Best match first; Largest first; Left to right; Top to bottom. Starts as Best match first.

## Wires in

- [Mask (white parts)](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire) _(needed)_: A black and white picture that says where an effect applies (white = yes).

## Wires out

- [Regions](https://github.com/GustafMos/rsmps/wiki/Regions-wire): Areas found in the picture (such as faces or objects), each with a box.

## Connect next

- [Tracker](https://github.com/GustafMos/rsmps/wiki/Tracker)
- [Effects On Regions](https://github.com/GustafMos/rsmps/wiki/Effects-On-Regions)
- [Blob Tracker](https://github.com/GustafMos/rsmps/wiki/Blob-Tracker)
