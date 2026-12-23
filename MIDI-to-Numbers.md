Turns the notes you play (or sing, through Audio to MIDI) into numbers: which note, how hard, whether a key is down, how many keys, and a knob.

| | |
| --- | --- |
| Family | Math & Utility |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. It already works on its own. To feed it, wire notes into MIDI.
2. Change Which note, Lowest note and Highest note in the panel until it does what you want. Lowest note: The note that gives From.
3. Its outputs are Note, Strength, Key down, Keys held and Knob: wire the ones you need into the nodes that use them.

## Settings

- **Which note**: Choices: Most recent; Highest held; Lowest held. Starts as Most recent.
- **Lowest note**: The note that gives From. Starts at 36. Goes from 0 to 126, whole numbers only.
- **Highest note**: The note that gives To. Starts at 84. Goes from 1 to 127, whole numbers only.
- **From**: Starts at 0. At least -1000000.
- **To**: Starts at 1. At least -1000000.
- **Glide ms**: Starts at 0. Goes from 0 to 2000.
- **Key down ms**: Starts at 5. Goes from 0 to 2000.
- **Key up ms**: Starts at 80. Goes from 0 to 5000.
- **CC number**: 1 = mod wheel, 7 = volume, 64 = sustain pedal. Starts at 1. Goes from 0 to 127, whole numbers only.

## Wires in

- [MIDI](https://github.com/GustafMos/rsmps/wiki/Notes-MIDI-wire) _(optional)_: Musical notes (MIDI).

## Wires out

- [Note](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Strength](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Key down](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Keys held](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Knob](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Envelope Follower](https://github.com/GustafMos/rsmps/wiki/Envelope-Follower)
- [MIDI Trigger](https://github.com/GustafMos/rsmps/wiki/MIDI-Trigger)
- [Beat Detector](https://github.com/GustafMos/rsmps/wiki/Beat-Detector)
