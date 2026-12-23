Shifts notes up or down, and can snap them to a musical scale.

| | |
| --- | --- |
| Family | Synth & MIDI |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire notes into MIDI.
2. Change Semitones, Octaves and Snap to scale in the panel until it does what you want.
3. Use the MIDI output: wire it into a node that takes notes.

## Needs to be wired

- **MIDI** _(needed)_: Wire notes here.

## Settings

- **Semitones**: Starts at 0 semitones. Goes from -24 to 24, whole numbers only.
- **Octaves**: Starts at 0. Goes from -4 to 4, whole numbers only.
- **Snap to scale**: Choices: Off; Major; Minor; Pentatonic major; Pentatonic minor; Blues; Dorian; Harmonic minor. Starts as Off.
- **Key**: Choices: C; C#; D; D#; E; F; F#; G; G#; A; A#; B. Starts as C.

## Wires in

- [MIDI](https://github.com/GustafMos/rsmps/wiki/Notes-MIDI-wire) _(needed)_: Musical notes (MIDI).

## Wires out

- [MIDI](https://github.com/GustafMos/rsmps/wiki/Notes-MIDI-wire): Musical notes (MIDI).

## Connect next

- [Audio to MIDI](https://github.com/GustafMos/rsmps/wiki/Audio-to-MIDI)
- [MIDI Keyboard](https://github.com/GustafMos/rsmps/wiki/MIDI-Keyboard)
- [Sampler](https://github.com/GustafMos/rsmps/wiki/Sampler)
