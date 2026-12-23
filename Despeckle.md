Removes isolated dust and specks from a cleaned drawing while leaving connected line art alone. A mark is a speck when it is no bigger than the size below and has no other ink nearby.

| | |
| --- | --- |
| Family | Filter |
| Added in | [0.5.0](https://github.com/GustafMos/rsmps/releases/tag/v0.5.0) (2026-11-16) |
| Last updated | [0.5.0](https://github.com/GustafMos/rsmps/releases/tag/v0.5.0) (2026-11-16) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image.
2. You can also wire a mask into Mask (optional).
3. Change Largest speck, Ink threshold and Light pinholes in the panel until it looks right. Largest speck: Marks up to this wide are removed when nothing else is around them.
4. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## Settings

- **Largest speck**: Marks up to this wide are removed when nothing else is around them. Starts at 4 pixels. Goes from 0.5 to 60.
- **Ink threshold**: How dark a pixel must be to count as a mark. Starts at 0.3. Goes from 0.02 to 0.95.
- **Light pinholes**: Small paper-colored holes inside dark areas are filled in. A switch, off to start with.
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

- [Compression Artifacts](https://github.com/GustafMos/rsmps/wiki/Compression-Artifacts)
- [Depth Scan](https://github.com/GustafMos/rsmps/wiki/Depth-Scan)
- [Turbulent Displace](https://github.com/GustafMos/rsmps/wiki/Turbulent-Displace)

## See it working

These templates use it. Open one and press play.

- **Scanned drawing cleanup** (template): Photos or scans of pencil drawings: remove the paper, keep the line.
