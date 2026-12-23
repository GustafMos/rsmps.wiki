Soft painted look: flattened color washes, darker pigment pooling at edges and a touch of paper grain.

| | |
| --- | --- |
| Family | Stylize |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image.
2. You can also wire a mask into Mask (optional).
3. Change Brush size, Softness and Edge darkening in the panel until it looks right. Edge darkening: Pigment pooling along outlines.
4. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## Settings

- **Brush size**: Starts at 3 pixels. Goes from 0.5 to 30.
- **Softness**: Starts at 0.35. Goes from 0 to 1.
- **Edge darkening**: Pigment pooling along outlines. Starts at 0.4. Goes from 0 to 1.
- **Paper texture**: Starts at 0.18. Goes from 0 to 1.
- **Paper grain size**: Starts at 3 pixels. Goes from 0.5 to 40.
- **Strength**: Starts at 0.9. Goes from 0 to 1.
- **Seed**: Starts at 0. Goes from 0 to 9999, whole numbers only.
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

## Connect next

- [Kuwahara](https://github.com/GustafMos/rsmps/wiki/Kuwahara)
- [Texture Overlay](https://github.com/GustafMos/rsmps/wiki/Texture-Overlay)
