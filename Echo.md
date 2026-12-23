Plain frame echoes: blends the current frame with earlier frames, each one fainter than the last, with no movement or recoloring.

| | |
| --- | --- |
| Family | Time |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.90.0-beta.54](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.54) (2026-12-23) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image.
2. Change Number of echoes, Echo spacing and Fade per echo in the panel until it looks right. Fade per echo: 0.6 = each echo is 60% as strong as the one before.
3. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## In more detail

Plain frame echoes: blends the current frame with earlier frames, each one fainter than the last, with no movement or recoloring. In a looping project the trail wraps around so the loop stays seamless. For echoes that drift, zoom or turn, see Feedback Warp; for endless recursion, see Feedback.

## Settings

- **Number of echoes**: Starts at 4. Goes from 0 to 16, whole numbers only.
- **Echo spacing**: Starts at 0.1 seconds. Goes from 0.01 to 5.
- **Fade per echo**: 0.6 = each echo is 60% as strong as the one before. Starts at 0.6. Goes from 0 to 1.
- **Trail style**: Choices: Smear; Glow. Starts as Smear.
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

- [Feedback](https://github.com/GustafMos/rsmps/wiki/Feedback)
- [Time Displace](https://github.com/GustafMos/rsmps/wiki/Time-Displace)
- [Frame Array](https://github.com/GustafMos/rsmps/wiki/Frame-Array)
