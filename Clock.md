Gives the project's loop as numbers you can wire into any setting.

| | |
| --- | --- |
| Family | Math & Utility |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.90.0-beta.24](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.24) (2026-12-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it. It needs no wires: it makes numbers by itself.
2. Wire Loop progress (0 to 1), Frame or Seconds into the settings you want to follow the loop.
3. Need the loop length, frame rate or project length? Tick "More numbers" to show them.

## In more detail

Gives the project's loop as numbers you can wire into any setting: progress through the loop, frame, seconds, and (when asked for) the loop length, frame rate and project length.

## Settings

- **More numbers**: Also gives the loop length, the frame rate and the length of the whole project. A switch, off to start with.

## Wires in

Nothing goes in: this node makes its result by itself.

## Wires out

- [Loop progress (0..1)](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Frame](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Seconds](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Loop length (s)](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Frame rate](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Length (s)](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Keyframes](https://github.com/GustafMos/rsmps/wiki/Keyframes)
