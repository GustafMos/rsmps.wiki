Use a mask as the image transparency: white keeps the image, black makes it see-through.

| | |
| --- | --- |
| Family | Composite |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image.
2. You can also wire a mask into Mask (optional).
3. Change Combine and Invert mask in the panel until it looks right.
4. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## Settings

- **Combine**: Choices: Multiply alpha; Replace alpha. Starts as Multiply alpha.
- **Invert mask**: A switch, off to start with.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [Mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire) _(optional)_: A black and white picture that says where an effect applies (white = yes).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Alpha to Mask](https://github.com/GustafMos/rsmps/wiki/Alpha-to-Mask)
- [Cutout](https://github.com/GustafMos/rsmps/wiki/Cutout)
- [Image to Mask](https://github.com/GustafMos/rsmps/wiki/Image-to-Mask)

## See it working

These templates use it. Open one and press play.

- **Picture from cloud** (template): A colorful orb gathers out of soft cloud over a dark sky, rests, and drifts apart again. Put your picture in its place.
