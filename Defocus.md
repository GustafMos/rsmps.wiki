Out-of-focus blur with a real camera look: the blur is a disc or polygon (bokeh), bright lights bloom into visible discs, and an optional depth map keeps the in-focus band sharp.

| | |
| --- | --- |
| Family | Filter |
| Added in | [0.5.0](https://github.com/GustafMos/rsmps/releases/tag/v0.5.0) (2026-11-16) |
| Last updated | [0.90.0-beta.55](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.55) (2026-12-23) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image.
2. You can also wire a picture into Depth and a mask into Mask (optional). A picture that carries a Depth layer (Attach Layer) is used without wiring Depth.
3. Change Max blur, Bokeh shape and Iris rotation in the panel until it looks right. Max blur: Radius of the out-of-focus disc.
4. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## Settings

- **Max blur**: Radius of the out-of-focus disc. Starts at 14 pixels. Goes from 0 to 300.
- **Bokeh shape**: Choices: Circle; Hexagon; Octagon. Starts as Circle.
- **Iris rotation**: Starts at 0 degrees. Goes from -180 to 180.
- **Threshold**: Areas brighter than this bloom into bokeh discs. Starts at 0.75. Goes from 0 to 1.
- **Highlight gain**: 0 = plain even blur. Starts at 4. Goes from 0 to 12.
- **Quality**: Choices: Draft; Normal; High. Starts as Normal.
- **Focal distance**: Depth value (0..1) that stays sharp. Only used when a depth image is wired. Starts at 0.5. Goes from 0 to 1.
- **Depth of field**: Depth band around the focus that stays fully sharp. Starts at 0.1. Goes from 0 to 0.95.
- **Smooth falloff**: A large Max blur stays smooth where the blur is only slight. Only used with a depth picture. A switch, on to start with.
- **Clean edges**: What is sharp stays out of the blur behind it: no glowing rim or bright specks along its outline. Only used with a depth picture. A switch, on to start with.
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
- [Depth](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).
- [Mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire) _(optional)_: A black and white picture that says where an effect applies (white = yes).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Blur](https://github.com/GustafMos/rsmps/wiki/Blur)
- [Directional Blur](https://github.com/GustafMos/rsmps/wiki/Directional-Blur)
- [Displace](https://github.com/GustafMos/rsmps/wiki/Displace)

## See it working

These templates use it. Open one and press play.

- **Donut with sprinkles** (template): A lumpy dough ring with pink icing, sprinkles on top, a plate, soft studio light and a blurred background. Change the colors and counts.
