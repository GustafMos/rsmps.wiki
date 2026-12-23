Makes a mask of where picture A is brighter than, darker than or about the same as picture B, or a number.

| | |
| --- | --- |
| Family | Mask |
| Added in | [0.90.0-beta.26](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.26) (2026-12-15) |
| Last updated | [0.90.0-beta.26](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.26) (2026-12-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into A. The bright half already shows as a mask.
2. Wire a second picture into B, or leave B empty and set B value.
3. Pick what to look for in Test, and add Softness if you like.
4. Wire the Mask output into the Mask socket of an effect to limit where it works.

## Needs to be wired

- **A** _(needed)_: Wire a picture into A.

## In more detail

Makes a mask of where one picture is brighter than, darker than or about the same as another picture, or a number.

## Settings

- **Test**: Choices: Brighter than B; Darker than B; About the same as B. Starts as Brighter than B.
- **B value**: Used when nothing is wired into B. Starts at 0.5. Goes from 0 to 1.
- **Tolerance**: How far apart two brightnesses may be and still count as the same. Starts at 0.1. Goes from 0 to 1.
- **Softness**: Starts at 0.02. Goes from 0 to 0.5.

## Wires in

- [A](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [B](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).

## Connect next

- [Image Math](https://github.com/GustafMos/rsmps/wiki/Image-Math)
- [Image to Mask](https://github.com/GustafMos/rsmps/wiki/Image-to-Mask)
- [Mask Levels](https://github.com/GustafMos/rsmps/wiki/Mask-Levels)
