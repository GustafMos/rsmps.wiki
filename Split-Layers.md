Splits an image into a foreground cutout and a background with the subject removed and filled in, ready for the Parallax node.

| | |
| --- | --- |
| Family | Composite |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image and a mask into Subject mask.
2. Change Erode, Feather foreground and Decontaminate edge in the panel until it looks right. Erode: Shrinks the foreground edge.
3. Its outputs are Foreground and Background: wire the ones you need into the nodes that use them.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.
- **Subject mask** _(needed)_: Wire a mask here.

## Settings

- **Erode**: Shrinks the foreground edge. Starts at 0.5 pixels. Goes from 0 to 50.
- **Feather foreground**: Starts at 0.75 pixels. Goes from 0 to 50.
- **Decontaminate edge**: Starts at 0.6. Goes from 0 to 1.
- **Dilate fill**: How far past the mask the background fill starts, so the subject halo is not smeared in. Starts at 4 pixels. Goes from 0 to 200.
- **Fill smoothness**: Starts at 0.5. Goes from 0 to 1.
- **Fill texture**: Starts at 0.7. Goes from 0 to 1.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [Subject mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire) _(needed)_: A black and white picture that says where an effect applies (white = yes).

## Wires out

- [Foreground](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Background](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Depth Slice](https://github.com/GustafMos/rsmps/wiki/Depth-Slice)
- [Parallax](https://github.com/GustafMos/rsmps/wiki/Parallax)
- [Depth from Image](https://github.com/GustafMos/rsmps/wiki/Depth-from-Image)
