Makes the volume pulse. With Stereo phase it swings the sound left and right (auto-pan).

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
2. Change Speed, Depth and Shape in the panel until it sounds right.
3. Use the Audio output: wire it into the next sound effect, or into Audio Output to hear it.

## Needs to be wired

- **Audio** _(needed)_: Wire a sound here.

## Settings

- **Speed**: Starts at 5 Hz. Goes from 0.05 to 30.
- **Depth**: Starts at 0.7. Goes from 0 to 1.
- **Shape**: Choices: Smooth; Triangle; Choppy. Starts as Smooth.
- **Stereo phase**: Auto-pan. Starts at 0. Goes from 0 to 1.

## Wires in

- [Audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire) _(needed)_: Sound.

## Wires out

- [Audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire): Sound.

## Connect next

- [Audio Filter](https://github.com/GustafMos/rsmps/wiki/Audio-Filter)
