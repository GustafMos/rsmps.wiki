Turn an image's transparency into a mask: opaque areas become white, see-through areas black.

| | |
| --- | --- |
| Family | Composite |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image.
2. Change Threshold and Invert in the panel until it does what you want. Threshold: 0 = keep soft edges. Above 0, anything more opaque than this becomes solid white, the rest black.
3. Use the Mask output: wire it into the Mask socket of an effect to limit where it works.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## Settings

- **Threshold**: 0 = keep soft edges. Above 0, anything more opaque than this becomes solid white, the rest black. Starts at 0. Goes from 0 to 1.
- **Invert**: A switch, off to start with.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).

## Wires out

- [Mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).

## Connect next

- [Set Alpha](https://github.com/GustafMos/rsmps/wiki/Set-Alpha)
- [Cutout](https://github.com/GustafMos/rsmps/wiki/Cutout)
- [Image to Mask](https://github.com/GustafMos/rsmps/wiki/Image-to-Mask)
