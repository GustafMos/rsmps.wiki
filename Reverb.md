Makes the sound seem to be in a room or hall.

| | |
| --- | --- |
| Family | Audio Effects |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a sound into Audio.
2. Change Size, Decay and Damping in the panel until it sounds right. Damping: Higher = darker tail.
3. Use the Audio output: wire it into the next sound effect, or into Audio Output to hear it.

## Needs to be wired

- **Audio** _(needed)_: Wire a sound here.

## Settings

- **Size**: Starts at 0.6. Goes from 0 to 1.
- **Decay**: Starts at 2.5 seconds. Goes from 0.1 to 20.
- **Damping**: Higher = darker tail. Starts at 0.4. Goes from 0 to 1.
- **Pre-delay ms**: Starts at 15. Goes from 0 to 250.
- **Width**: Starts at 1. Goes from 0 to 1.
- **Mix**: Starts at 0.3. Goes from 0 to 1.

## Wires in

- [Audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire) _(needed)_: Sound.

## Wires out

- [Audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire): Sound.
