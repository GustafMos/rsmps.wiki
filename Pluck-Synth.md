A guitar-like plucked string instrument. Connect MIDI to it.

| | |
| --- | --- |
| Family | Synth & MIDI |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. It already works on its own. To feed it, wire notes into MIDI.
2. Change Ring time, Brightness and Damp on release in the panel until it sounds right. Damp on release: Mutes the string when the key is released.
3. Use the Audio output: wire it into the next sound effect, or into Audio Output to hear it.

## Settings

- **Ring time**: Starts at 2.5 seconds. Goes from 0.1 to 12.
- **Brightness**: Starts at 0.6. Goes from 0 to 1.
- **Damp on release**: Mutes the string when the key is released. A switch, on to start with.
- **Volume**: Starts at -8 dB. Goes from -60 to 6.

## Wires in

- [MIDI](https://github.com/GustafMos/rsmps/wiki/Notes-MIDI-wire) _(optional)_: Musical notes (MIDI).

## Wires out

- [Audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire): Sound.

## Connect next

- [Sampler](https://github.com/GustafMos/rsmps/wiki/Sampler)
- [Synth](https://github.com/GustafMos/rsmps/wiki/Synth)
