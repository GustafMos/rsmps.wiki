Splits the color channels in time and space: red from a moment earlier, blue from a moment later, each optionally nudged sideways.

| | |
| --- | --- |
| Family | Filter |
| Added in | [0.5.0](https://github.com/GustafMos/rsmps/releases/tag/v0.5.0) (2026-11-16) |
| Last updated | [0.90.0-beta.45](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.45) (2026-12-22) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image.
2. You can also wire a mask into Mask (optional).
3. Change Red frame offset, Green frame offset and Blue frame offset in the panel until it looks right. Red frame offset: Negative = earlier, positive = later. Each different offset re-renders the input once.
4. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## In more detail

Splits the color channels in time and space: red from a moment earlier, blue from a moment later, each optionally nudged sideways. Anything that moves gets a rainbow-edged time smear; a still picture only gets the spatial split.

## Settings

- **Red frame offset**: Negative = earlier, positive = later. Each different offset re-renders the input once. Starts at -3. Goes from -120 to 120, whole numbers only.
- **Green frame offset**: Starts at 0. Goes from -120 to 120, whole numbers only.
- **Blue frame offset**: Starts at 3. Goes from -120 to 120, whole numbers only.
- **Red shift X**: Starts at 0 pixels. Goes from -200 to 200.
- **Red shift Y**: Starts at 0 pixels. Goes from -200 to 200.
- **Green shift X**: Starts at 0 pixels. Goes from -200 to 200.
- **Green shift Y**: Starts at 0 pixels. Goes from -200 to 200.
- **Blue shift X**: Starts at 0 pixels. Goes from -200 to 200.
- **Blue shift Y**: Starts at 0 pixels. Goes from -200 to 200.
- **Live delay** _(advanced)_: On a live source: By pictures counts drawn pictures, so the delay grows when the computer is slow. By the clock keeps the delay the same in seconds and gets choppier instead. Choices: By pictures; By the clock. Starts as By pictures.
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

- [Slit Scan](https://github.com/GustafMos/rsmps/wiki/Slit-Scan)
- [Datamosh](https://github.com/GustafMos/rsmps/wiki/Datamosh)
- [Digital Glitch](https://github.com/GustafMos/rsmps/wiki/Digital-Glitch)
