Gives a picture the overall brightness and colors of another picture, so two shots look like they belong together.

| | |
| --- | --- |
| Family | Color |
| Added in | [0.90.0-beta.26](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.26) (2026-12-15) |
| Last updated | [0.90.0-beta.26](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.26) (2026-12-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire the picture to fix into Image.
2. Wire the picture to look like into Reference.
3. Use Amount to blend: 0 is the original, 1 is a full match.
4. Turn off Match brightness or Match color to take only one of the two.

## Needs to be wired

- **Image** _(needed)_: Wire the picture to fix into Image.
- **Reference** _(needed)_: Wire the picture to look like into Reference.

## In more detail

Make a picture look like another: it takes on the overall brightness and colors of the reference picture.

## Settings

- **Amount**: 0 keeps the picture as it is, 1 matches the reference fully. Starts at 1. Goes from 0 to 1.
- **Match brightness**: Make it as bright, and as contrasty, as the reference. A switch, on to start with.
- **Match color**: Give it the same overall tint and richness of color as the reference. A switch, on to start with.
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
- [Reference](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).
- [Mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire) _(optional)_: A black and white picture that says where an effect applies (white = yes).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Color Wheels](https://github.com/GustafMos/rsmps/wiki/Color-Wheels)
- [White Balance](https://github.com/GustafMos/rsmps/wiki/White-Balance)
- [Image Math](https://github.com/GustafMos/rsmps/wiki/Image-Math)
