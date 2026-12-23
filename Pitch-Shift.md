Moves the pitch up or down by a number of semitones without changing the speed.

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
2. Change Shift, Grain size and Mix in the panel until it sounds right.
3. Use the Audio output: wire it into the next sound effect, or into Audio Output to hear it.

## Needs to be wired

- **Audio** _(needed)_: Wire a sound here.

## Settings

- **Shift**: Starts at 7 semitones. Goes from -24 to 24.
- **Grain size**: Length of each small piece of sound that is moved, in milliseconds. Starts at 60. Goes from 20 to 150.
- **Mix**: Starts at 1. Goes from 0 to 1.

## Wires in

- [Audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire) _(needed)_: Sound.

## Wires out

- [Audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire): Sound.

## Connect next

- [Chorus](https://github.com/GustafMos/rsmps/wiki/Chorus)
- [Pitch Correction](https://github.com/GustafMos/rsmps/wiki/Pitch-Correction)
