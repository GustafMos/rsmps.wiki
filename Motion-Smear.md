Repeating datamosh: a held frame is dragged along the motion of the playing clip, so shapes smear, bloom and melt like a video that lost its key frames.

| | |
| --- | --- |
| Family | Time |
| Added in | [0.6.0](https://github.com/GustafMos/rsmps/releases/tag/v0.6.0) (2026-11-16) |
| Last updated | [0.90.0-beta.54](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.54) (2026-12-23) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Moving clip.
2. You can also wire a picture into Held frame (optional).
3. Change Key frame every, Held frame number and Bleed in the panel until it looks right. Bleed: 0 = the held frame stays frozen, 1 = follows the motion exactly, 2+ = exaggerated.
4. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **Moving clip** _(needed)_: Wire a picture here.

## In more detail

Repeating datamosh: a held frame is dragged along the motion of the playing clip, so shapes smear, bloom and melt like a video that lost its key frames. A fresh key frame every few frames snaps it back, so it keeps repeating on its own. Needs moving footage; a still picture comes back unchanged. To mosh just one chosen span of the loop use Datamosh.

## Settings

- **Key frame every**: In frames. Cost: playing forward = one flow estimate (about 12 small passes) and one warp per frame. The first frame after a jump in time replays the motion since the last key frame: up to this many estimates. Pick a number that divides the loop length so the loop seam is a key frame. Starts at 24. Goes from 2 to 600, whole numbers only.
- **Held frame number**: -1 = each key frame is the clip's own frame at that moment. Otherwise every key frame shows this one frame of the clip (or of the Held frame input). Starts at -1. At least -1.
- **Bleed**: 0 = the held frame stays frozen, 1 = follows the motion exactly, 2+ = exaggerated. Starts at 1. Goes from 0 to 3.
- **Block size**: Motion is applied per block: larger = chunkier, more macroblock look. 1 = per pixel. Wire Pixelate's Pixel size in, or pick it under Same pixel size as..., and each block is one art pixel; type a whole multiple of it for bigger blocks that stay on the pixel grid. Starts at 16 pixels. Goes from 1 to 128.
- **Flow resolution**: Motion is measured at this fraction of the picture size. Starts at 0.5. Goes from 0.1 to 1.
- **Live delay** _(advanced)_: On a live source: By pictures counts drawn pictures, so the delay grows when the computer is slow. By the clock keeps the delay the same in seconds and gets choppier instead. Choices: By pictures; By the clock. Starts as By pictures.

## Wires in

- [Moving clip](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [Held frame](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Echo](https://github.com/GustafMos/rsmps/wiki/Echo)
- [Feedback](https://github.com/GustafMos/rsmps/wiki/Feedback)
- [Time Displace](https://github.com/GustafMos/rsmps/wiki/Time-Displace)
