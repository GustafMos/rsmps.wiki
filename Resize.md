Change the image resolution by percent, to a given height / width / long side, or to an exact size.

| | |
| --- | --- |
| Family | Transform |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.90.0-beta.19](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.19) (2026-12-14) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image.
2. Change Resize by, Scale and Width in the panel until it looks right.
3. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## Settings

- **Resize by**: Choices: Scale by percent; Fit height; Fit width; Fit long side; Exact size. Starts as Scale by percent.
- **Scale**: Starts at 50 percent. Goes from 1 to 1000.
- **Width**: Starts at 512. Goes from 1 to 16000, whole numbers only.
- **Height**: Starts at 512. Goes from 1 to 16000, whole numbers only.
- **Long side**: Starts at 512. Goes from 1 to 16000, whole numbers only.
- **Filter**: Clean averages every covered pixel when shrinking, so there is no aliasing. When enlarging it behaves like Smooth. Choices: Clean; Smooth; Sharp. Starts as Clean.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Render Scale](https://github.com/GustafMos/rsmps/wiki/Render-Scale)
- [Transform](https://github.com/GustafMos/rsmps/wiki/Transform)
