Quick tweaks in one node: exposure, contrast, brightness, saturation, gamma, hue, temperature and tint, applied to the stored (display) values.

| | |
| --- | --- |
| Family | Color |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.90.0-beta.28](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.28) (2026-12-15) |
| Used in | 6 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image.
2. You can also wire a mask into Mask (optional).
3. Change Exposure, Contrast and Brightness in the panel until it looks right.
4. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## In more detail

Quick tweaks in one node: exposure, contrast, brightness, saturation, gamma, hue, temperature and tint, applied to the stored (display) values. For grading that behaves like the tools of a grading app use White Balance, Saturation / Vibrance, Color Wheels, Curves, Exposure, Color Space and LUT.

## Settings

- **Exposure**: Starts at 0. Goes from -4 to 4.
- **Contrast**: Starts at 1. Goes from 0 to 3.
- **Brightness**: Starts at 0. Goes from -1 to 1.
- **Saturation**: Starts at 1. Goes from 0 to 3.
- **Gamma**: Starts at 1. Goes from 0.1 to 4.
- **Hue**: Starts at 0 degrees. Goes from -180 to 180.
- **Temperature**: Starts at 0. Goes from -1 to 1.
- **Tint**: Starts at 0. Goes from -1 to 1.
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

- [Curves](https://github.com/GustafMos/rsmps/wiki/Curves)
- [White Balance](https://github.com/GustafMos/rsmps/wiki/White-Balance)
- [Color Space](https://github.com/GustafMos/rsmps/wiki/Color-Space)

## See it working

These templates use it. Open one and press play.

- **Scan line relief** (template): Turns scanned lines into lit, raised relief.
