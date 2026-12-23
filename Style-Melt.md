A transition where picture A is repainted in the texture and colours of picture B, melts into its shapes and settles as B.

| | |
| --- | --- |
| Family | Filter |
| Added in | [0.17.0](https://github.com/GustafMos/rsmps/releases/tag/v0.17.0) (2026-11-20) |
| Last updated | [0.90.0-beta.55](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.55) (2026-12-23) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into A (from) and a picture into B (to).
2. Change Driven by, Progress and Strength in the panel until it looks right. Driven by: Progress setting: move or wire Progress yourself. The other two run the transition over the length of the project.
3. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **A (from)** _(needed)_: Wire a picture here.
- **B (to)** _(needed)_: Wire a picture here.

## In more detail

A transition where picture A is repainted with the texture and colours of picture B, melts into its shapes and settles as B: the look of the "AI style transfer" transitions in music videos, made without a neural network.

## Settings

- **Driven by**: Progress setting: move or wire Progress yourself. The other two run the transition over the length of the project. Choices: Progress setting; A to B over the loop; A to B and back. Starts as Progress setting.
- **Progress**: 0 = picture A, 1 = picture B. Wire a number here to animate it. Starts at 0.5. Goes from 0 to 1.
- **Strength**: How wild the middle of the transition is. 0 is a soft dissolve. Starts at 1. Goes from 0 to 2.
- **Patch size %**: Size of the pieces of texture that are moved around, percent of the picture width. Starts at 6. Goes from 1 to 30.
- **Shuffle**: How far a piece of texture lands from where it came from. Starts at 0.6. Goes from 0 to 2.
- **Follow outlines**: How much the texture is dragged along the outlines of the shapes. Starts at 0.6. Goes from 0 to 2.
- **Texture size %**: What counts as texture: details smaller than this, percent of the picture width. Starts at 1.5. Goes from 0.3 to 8.
- **Texture boost**: Makes the borrowed texture stronger in the middle of the transition. Starts at 0.8. Goes from 0 to 3.
- **Churn**: How much the patches crawl during one loop. 0 = they only move with Progress. Starts at 1. Goes from 0 to 6.
- **Seed**: Starts at 1. Goes from 0 to 999, whole numbers only.

## Wires in

- [A (from)](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [B (to)](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [AI Style Transfer](https://github.com/GustafMos/rsmps/wiki/AI-Style-Transfer)
- [Morph / Transition (timed)](https://github.com/GustafMos/rsmps/wiki/Morph-Transition-timed)
- [Liquid Warp](https://github.com/GustafMos/rsmps/wiki/Liquid-Warp)
