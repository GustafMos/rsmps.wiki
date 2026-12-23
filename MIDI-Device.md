Notes from a connected MIDI keyboard or controller.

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
2. Pick the device in MIDI device. Change Channel and Transpose in the panel until it does what you want. Channel: 0 = all.
3. Use the MIDI output: wire it into a node that takes notes.

## Settings

- **MIDI device**: Leave on "All devices" to listen to every connected MIDI input. A device chosen from the ones connected to this computer.
- **Channel**: 0 = all. Starts at 0. Goes from 0 to 16, whole numbers only.
- **Transpose**: Starts at 0 semitones. Goes from -48 to 48, whole numbers only.

## Wires in

Nothing goes in: this node makes its result by itself.

## Wires out

- [MIDI](https://github.com/GustafMos/rsmps/wiki/Notes-MIDI-wire): Musical notes (MIDI).

## Connect next

- [MIDI Keyboard](https://github.com/GustafMos/rsmps/wiki/MIDI-Keyboard)
- [Audio to MIDI](https://github.com/GustafMos/rsmps/wiki/Audio-to-MIDI)
- [FM Synth](https://github.com/GustafMos/rsmps/wiki/FM-Synth)
