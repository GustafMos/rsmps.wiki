Turns the image into two tones depending on brightness, and also outputs the result as a mask. Give a tone a see-through color (lower its alpha) to keep only the other tone.

| | |
| --- | --- |
| Family | Color |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.72.1](https://github.com/GustafMos/rsmps/releases/tag/v0.72.1) (2026-12-01) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image.
2. You can also wire a mask into Mask (optional).
3. Change Threshold, Softness and Low color in the panel until it looks right. Softness: 0 = hard edge between the two tones.
4. Its outputs are Image and Mask: wire the ones you need into the nodes that use them.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## Settings

- **Threshold**: Starts at 0.5. Goes from 0 to 1.
- **Softness**: 0 = hard edge between the two tones. Starts at 0. Goes from 0 to 0.5.
- **Low color**: A color, starting at #000000.
- **High color**: A color, starting at #ffffff.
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
- [Mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).

## Connect next

- [Film Emulation](https://github.com/GustafMos/rsmps/wiki/Film-Emulation)
- [Recolor](https://github.com/GustafMos/rsmps/wiki/Recolor)
