Turns every note into a chord: one key, several notes.

| | |
| --- | --- |
| Family | Synth & MIDI |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.8.0](https://github.com/GustafMos/rsmps/releases/tag/v0.8.0) (2026-11-19) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire notes into MIDI.
2. Change Chord, Scale and Key in the panel until it does what you want.
3. Use the MIDI output: wire it into a node that takes notes.

## Needs to be wired

- **MIDI** _(needed)_: Wire notes here.

## Settings

- **Chord**: Choices: In key: triad; In key: seventh; Major; Minor; Diminished; Augmented; Suspended 2nd; Suspended 4th; Sixth; Dominant 7th; Major 7th; Minor 7th; Power chord; Octaves. Starts as Major.
- **Scale**: In key: the chord is built from the notes of this scale, so every note gets the chord that belongs to it (in C major: C major, D minor, E minor, F major ...). Sing or play a melody and the harmony follows the key. Choices: Major; Minor; Pentatonic major; Pentatonic minor; Blues; Dorian; Harmonic minor. Starts as Major.
- **Key**: Choices: C; C#; D; D#; E; F; F#; G; G#; A; A#; B. Starts as C.
- **Inversion**: Starts at 0. Goes from 0 to 3, whole numbers only.
- **Add bass**: Adds a bass note one octave down. A switch, off to start with.

## Wires in

- [MIDI](https://github.com/GustafMos/rsmps/wiki/Notes-MIDI-wire) _(needed)_: Musical notes (MIDI).

## Wires out

- [MIDI](https://github.com/GustafMos/rsmps/wiki/Notes-MIDI-wire): Musical notes (MIDI).
