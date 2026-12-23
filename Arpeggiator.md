Plays the notes you hold one after another as a pattern, in time with the tempo.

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
2. Change Tempo BPM, Speed and Pattern in the panel until it does what you want.
3. Use the MIDI output: wire it into a node that takes notes.

## Needs to be wired

- **MIDI** _(needed)_: Wire notes here.

## Settings

- **Tempo BPM**: Starts at 120. Goes from 30 to 300.
- **Speed**: Choices: Quarter notes; Eighth notes; Eighth triplets; Sixteenth notes; Sixteenth triplets; Thirty-second notes. Starts as Eighth notes.
- **Pattern**: Choices: Up; Down; Up and down; Random; As played. Starts as Up.
- **Octave range**: Starts at 1. Goes from 1 to 4, whole numbers only.
- **Note length**: Starts at 0.6. Goes from 0.05 to 1.

## Wires in

- [MIDI](https://github.com/GustafMos/rsmps/wiki/Notes-MIDI-wire) _(needed)_: Musical notes (MIDI).

## Wires out

- [MIDI](https://github.com/GustafMos/rsmps/wiki/Notes-MIDI-wire): Musical notes (MIDI).

## Connect next

- [Drum Machine](https://github.com/GustafMos/rsmps/wiki/Drum-Machine)
