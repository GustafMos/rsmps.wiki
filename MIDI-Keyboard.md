Play notes from your computer keyboard (A W S E D F T G Y H U J K...) or the on-screen piano while this node is selected. Digits 1-9 pick the octave.

| | |
| --- | --- |
| Family | Synth & MIDI |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.90.0-beta.46](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.46) (2026-12-22) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it. It needs no wires: it makes notes by itself.
2. Change Octave, Key strength and Transpose in the panel until it does what you want. Octave: 5 is the normal middle range: the A key plays middle C. Z / X move the octave down / up.
3. Use the MIDI output: wire it into a node that takes notes.

## Settings

- **Octave**: 5 is the normal middle range: the A key plays middle C. Z / X move the octave down / up. Starts at 5. Goes from 1 to 9, whole numbers only.
- **Key strength**: Keys C / V make it softer / harder. Starts at 0.8. Goes from 0.05 to 1.
- **Transpose**: Starts at 0 semitones. Goes from -24 to 24, whole numbers only.
- **Sustain pedal**: Released keys keep sounding until this is turned off. A switch, off to start with.
- **Latch**: Press to start, press again to stop. A switch, off to start with.

## Wires in

Nothing goes in: this node makes its result by itself.

## Wires out

- [MIDI](https://github.com/GustafMos/rsmps/wiki/Notes-MIDI-wire): Musical notes (MIDI).

## Connect next

- [MIDI Device](https://github.com/GustafMos/rsmps/wiki/MIDI-Device)
- [Audio to MIDI](https://github.com/GustafMos/rsmps/wiki/Audio-to-MIDI)
- [MIDI Transpose](https://github.com/GustafMos/rsmps/wiki/MIDI-Transpose)
