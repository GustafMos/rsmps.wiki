Sets the black point, white point and midtones, and limits the output range.

| | |
| --- | --- |
| Family | Color |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.90.0-beta.28](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.28) (2026-12-15) |
| Used in | 4 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image.
2. You can also wire a mask into Mask (optional).
3. Change Input black, Input white and Gamma in the panel until it looks right. Gamma: Above 1 brightens the midtones.
4. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## Settings

- **Input black**: Starts at 0. Goes from 0 to 1.
- **Input white**: Starts at 1. Goes from 0 to 1.
- **Gamma**: Above 1 brightens the midtones. Starts at 1. Goes from 0.1 to 4.
- **Output black**: Starts at 0. Goes from 0 to 1.
- **Output white**: Starts at 1. Goes from 0 to 1.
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

- [Color Correct](https://github.com/GustafMos/rsmps/wiki/Color-Correct)
- [Color Wheels](https://github.com/GustafMos/rsmps/wiki/Color-Wheels)
- [Curves](https://github.com/GustafMos/rsmps/wiki/Curves)

## See it working

These templates use it. Open one and press play.

- **Broken Broadcast** (template): A head in side light and drifting smoke, seen as a failing video signal: streaks, leaking blue light and torn lines. Loops exactly. Swap the made head for your own portrait.
- **Glow Blobs** (template): Your clip melted into soft bright cyan shapes on near-black, with a strong blue glow, fine scan lines and a thin frame. Change Blob size to taste.
- **Teal and orange grade** (template): The classic split-tone look on a colorful test field. Move the same nodes in front of your clip.
