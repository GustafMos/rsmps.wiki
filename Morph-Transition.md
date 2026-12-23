Fades or morphs from picture A to picture B. Move Progress to change how far it has gone.

| | |
| --- | --- |
| Family | Filter |
| Added in | [0.5.0](https://github.com/GustafMos/rsmps/releases/tag/v0.5.0) (2026-11-16) |
| Last updated | [0.74.3](https://github.com/GustafMos/rsmps/releases/tag/v0.74.3) (2026-12-05) |
| Used in | 2 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire the first picture into A and the second into B.
2. Pick a Style, for example Crossfade for a plain fade.
3. Press Fader on the viewer, then drag the fader along the bottom of the viewer to fade while you watch or stream.

## Needs to be wired

- **A (from)** _(needed)_: Wire the picture you fade from into A.
- **B (to)** _(needed)_: Wire the picture you fade to into B.

## In more detail

Changes from picture A to picture B with a chosen style: dither dissolves (ordered, blue-noise, halftone dots, mosaic, pixelate-through), wipes (luma, iris, clock, burn, ripple), warps (zoom, melt, liquid, push, spin) and glitch cuts. Progress 0 is exactly A and 1 is exactly B. Wire an Animate, Keyframes or Envelope Follower node into Progress to drive it. A and B can have different sizes: B is fitted to A.

## Settings

- **Style**: Choices: Blend · Crossfade; Blend · Flash white; Blend · Dip to color; Dither · Ordered 2×2; Dither · Ordered 4×4; Dither · Ordered 8×8; Dither · Blue noise; Dither · Diffusion; Dither · Random pixels; Dither · Halftone; Dither · Scan lines; Dither · Mosaic flip; Dither · Pixelate; Dither · Palette; Wipe · Luma; Wipe · Iris; Wipe · Clock; Wipe · Linear; Wipe · Cloudy noise; Wipe · Burn; Wipe · Ripple; Warp · Cross zoom; Warp · Melt; Warp · Liquid; Warp · Push / slide; Warp · Spin; Glitch · Block smear; Glitch · Streak wipe; Glitch · Glitch cut; Glitch · RGB split fade; Glitch · TV roll. Starts as Dither · Ordered 4×4.
- **Softness**: Width of the soft edge between the two pictures. Starts at 0.15. Goes from 0 to 1.
- **Pattern size**: Size of the dither cells, blocks, dots, lines or noise features. Starts at 24 pixels. Goes from 1 to 400.
- **Direction**: Wipe, push and melt direction (0 = towards the right). Starts at 0 degrees. Goes from -180 to 180.
- **Strength**: How strong the warping, glow or glitch is. Starts at 0.5. Goes from 0 to 1.
- **Seed**: Starts at 1. Goes from 0 to 9999, whole numbers only.
- **Center**: Where iris, clock, ripple, zoom and spin start. Two numbers, starting at 0.5 and 0.5 of the picture size (0 to 1).
- **Edge / dip color**: Burn glow, flash tint and the color to dip through. Less opacity makes the glow or dip weaker. Wire a picture to color the glow pixel by pixel. A color, starting at #ff8c1a.
- **Luma from**: Where the brightness is taken from. Choices: Picture A; Picture B; The Map input. Starts as Picture A.
- **Reverse the order**: Swap which parts change first (dark/bright, inside/outside, start/end). A switch, off to start with.
- **Fit B to A**: Choices: Fill; Stretch. Starts as Fill.
- **Progress**: 0 = picture A, 1 = picture B. Wire a number here to animate it. Starts at 0.5. Goes from 0 to 1.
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

- [A (from)](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [B (to)](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [Map](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).
- [Mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire) _(optional)_: A black and white picture that says where an effect applies (white = yes).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Switch](https://github.com/GustafMos/rsmps/wiki/Switch)

## See it working

These templates use it. Open one and press play.

- **Cut with a custom transition** (template): Two clips on a Media Timeline with an iris transition on the cut, built in its own frame. Put your clips in place of the two pictures.
