Finds outlines where brightness or transparency changes sharply (Sobel). Also outputs the edges as a mask.

| | |
| --- | --- |
| Family | Filter |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image.
2. You can also wire a mask into Mask (optional).
3. Change Result, Strength and Threshold in the panel until it looks right. Threshold: Edges weaker than this are ignored.
4. Its outputs are Image and Edges: wire the ones you need into the nodes that use them.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## Settings

- **Result**: Choices: Lines on black; Lines over the image; Lines only. Starts as Lines on black.
- **Strength**: Starts at 2. Goes from 0 to 10.
- **Threshold**: Edges weaker than this are ignored. Starts at 0.1. Goes from 0 to 1.
- **Thickness**: Starts at 1 pixels. Goes from 0.5 to 12.
- **Line color**: A color, starting at #ffffff.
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
- [Edges](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).

## Connect next

- [Line Art](https://github.com/GustafMos/rsmps/wiki/Line-Art)
- [Line Displacement](https://github.com/GustafMos/rsmps/wiki/Line-Displacement)
- [Depth Scan](https://github.com/GustafMos/rsmps/wiki/Depth-Scan)
