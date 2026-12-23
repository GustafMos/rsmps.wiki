Old tube-television look in one node: curved screen, scanlines, RGB phosphor mask, glow and edge falloff.

| | |
| --- | --- |
| Family | Stylize |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.90.0-beta.49](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.49) (2026-12-22) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image.
2. You can also wire a mask into Mask (optional).
3. Change Screen curvature, Scanlines and RGB phosphor mask in the panel until it looks right.
4. Press play to see the tube move (Movement), and wire Image into Output to keep the result.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## Settings

- **Screen curvature**: Starts at 0.25. Goes from 0 to 1.
- **Scanlines**: Starts at 0.4. Goes from 0 to 1.
- **RGB phosphor mask**: Starts at 0.3. Goes from 0 to 1.
- **Glow**: Starts at 0.35. Goes from 0 to 1.
- **Line size**: Height of one scanline; the phosphor stripes use the same size. Starts at 3 pixels. Goes from 1.5 to 24.
- **Movement**: Life in the tube: a rolling refresh, flicker and unsteady lines. 0 = a still screen. Starts at 0.5. Goes from 0 to 1.
- **Refresh roll**: A soft bright band running down the screen. 0 = off; the shake and flicker stay. Starts at 0.2. Goes from 0 to 1.
- **Line jitter**: How much the lines shake. Above about 0.6 the set starts to misbehave: glitches come and go. Starts at 0.5. Goes from 0 to 1.
- **Black outside**: A switch, on to start with.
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

- [CRT Display](https://github.com/GustafMos/rsmps/wiki/CRT-Display)
- [Scanlines](https://github.com/GustafMos/rsmps/wiki/Scanlines)
- [Analog Video](https://github.com/GustafMos/rsmps/wiki/Analog-Video)
