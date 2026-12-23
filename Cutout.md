Applies a mask as the image alpha (alpha x mask), with optional edge shrink, feather and color decontamination of the fringe.

| | |
| --- | --- |
| Family | Composite |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | 2 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image and a mask into Mask.
2. Change Invert mask, Erode and Feather in the panel until it looks right.
3. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.
- **Mask** _(needed)_: Wire a mask here.

## Settings

- **Invert mask**: A switch, off to start with.
- **Erode**: Starts at 0 pixels. Goes from 0 to 50.
- **Feather**: Starts at 0 pixels. Goes from 0 to 50.
- **Despill**: Replaces the color of semi-transparent edge pixels with color from the inside of the subject. Starts at 0.6. Goes from 0 to 1.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [Mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire) _(needed)_: A black and white picture that says where an effect applies (white = yes).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Alpha to Mask](https://github.com/GustafMos/rsmps/wiki/Alpha-to-Mask)
- [Set Alpha](https://github.com/GustafMos/rsmps/wiki/Set-Alpha)
- [Image to Mask](https://github.com/GustafMos/rsmps/wiki/Image-to-Mask)
