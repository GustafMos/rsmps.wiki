Turns any sound (a file or something you recorded) into an instrument you can play with notes, chop into slices across the keys, or spread a list of sounds over the keys as pads.

| | |
| --- | --- |
| Family | Synth & MIDI |
| Added in | [0.5.0](https://github.com/GustafMos/rsmps/releases/tag/v0.5.0) (2026-11-16) |
| Last updated | [0.5.0](https://github.com/GustafMos/rsmps/releases/tag/v0.5.0) (2026-11-16) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. It already works on its own. To feed it, wire notes into MIDI.
2. Choose your file in Sound. Change Play mode, Root note and Fine tune in the panel until it sounds right. Root note: The note the sample was recorded at.
3. Use the Audio output: wire it into the next sound effect, or into Audio Output to hear it.

## Settings

- **Sound**: Your own files: drop them on the node or choose them here.
- **Play mode**: Choices: Pitched hold; Pitched one-shot; Slices; One sound per key. Starts as Pitched hold.
- **Root note**: The note the sample was recorded at. Starts at 60. Goes from 0 to 127, whole numbers only.
- **Fine tune**: In cents. Starts at 0. Goes from -1200 to 1200.
- **Start**: Starts at 0 seconds. Goes from 0 to 600.
- **End**: 0 = whole sound. Starts at 0 seconds. Goes from 0 to 600.
- **Reverse** _(advanced)_: Play the sound backwards. A switch, off to start with.
- **Loop while held**: A switch, off to start with.
- **Loop start** _(advanced)_: Starts at 0 seconds. Goes from 0 to 600.
- **Loop end** _(advanced)_: 0 = End. Starts at 0 seconds. Goes from 0 to 600.
- **Slices**: Starts at 8. Goes from 2 to 64, whole numbers only.
- **First key** _(advanced)_: The note that plays the first slice, or the first sound of the list in One sound per key. Starts at 36. Goes from 0 to 100, whole numbers only.
- **Choke group size** _(advanced)_: One sound per key: keys in blocks of this many cut each other off, like an open and a closed hi-hat. 0 = off. Starts at 0. Goes from 0 to 16, whole numbers only.
- **Attack ms**: Starts at 2. Goes from 0 to 5000.
- **Decay ms** _(advanced)_: Starts at 200. Goes from 1 to 5000.
- **Sustain** _(advanced)_: Starts at 1. Goes from 0 to 1.
- **Release ms**: Starts at 80. Goes from 1 to 8000.
- **Velocity** _(advanced)_: Starts at 0.7. Goes from 0 to 1.
- **Pan** _(advanced)_: Starts at 0. Goes from -1 to 1.
- **Notes at once** _(advanced)_: Starts at 12. Goes from 1 to 24, whole numbers only.
- **Volume**: Starts at -3 dB. Goes from -60 to 12.

## Wires in

- [MIDI](https://github.com/GustafMos/rsmps/wiki/Notes-MIDI-wire) _(optional)_: Musical notes (MIDI).

## Wires out

- [Audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire): Sound.

## Connect next

- [Audio to MIDI](https://github.com/GustafMos/rsmps/wiki/Audio-to-MIDI)
- [Drum Synth](https://github.com/GustafMos/rsmps/wiki/Drum-Synth)
- [MIDI Device](https://github.com/GustafMos/rsmps/wiki/MIDI-Device)
