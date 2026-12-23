Make any animation or video repeat without a visible jump: the start of the loop is cross-faded with the footage that comes after the end.

| | |
| --- | --- |
| Family | Time |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.90.0-beta.24](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.24) (2026-12-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image.
2. Change Crossfade and Curve in the panel until it looks right. Crossfade: Seconds at the start of the loop that fade in from the footage after the end. Longer = smoother but more ghosting.
3. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## Settings

- **Crossfade**: Seconds at the start of the loop that fade in from the footage after the end. Longer = smoother but more ghosting. Starts at 0.5 seconds. Goes from 0 to 30.
- **Curve**: Choices: Linear; Ease in; Ease out; Smooth. Starts as Smooth.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Loop Sync](https://github.com/GustafMos/rsmps/wiki/Loop-Sync)
- [Repeat](https://github.com/GustafMos/rsmps/wiki/Repeat)
