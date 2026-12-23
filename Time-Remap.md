Change how footage plays: faster, slower, backwards, back-and-forth, or held to a lower frame rate for a stop-motion look.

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
2. Change Speed, Reverse and Ping-pong in the panel until it looks right. Speed: 1 = normal, 2 = twice as fast, 0.5 = half speed, negative plays backwards.
3. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## Settings

- **Speed**: 1 = normal, 2 = twice as fast, 0.5 = half speed, negative plays backwards. Starts at 1. Goes from -16 to 16.
- **Reverse**: A switch, off to start with.
- **Ping-pong**: Plays forward, then backward, then forward again. Use speed 2 to fit one there-and-back into the loop. A switch, off to start with.
- **Repeat**: Off holds the last frame instead of starting over. A switch, on to start with.
- **Stop-motion fps**: Show a new frame only this many times per second. 0 = off. Starts at 0 Hz. Goes from 0 to 120.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Freeze Frame](https://github.com/GustafMos/rsmps/wiki/Freeze-Frame)
- [Loop Sync](https://github.com/GustafMos/rsmps/wiki/Loop-Sync)
