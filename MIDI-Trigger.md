Gives a pulse every time a note starts: rises fast, then falls away. Great for bounces and flashes on each beat or note.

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
2. Change Rise ms, Fall ms and Held level in the panel until it does what you want. Held level: 0 = a short pulse even if the key stays down.
3. Use the Pulse output: wire it into the small socket beside any setting to make that setting follow it.

## Settings

- **Rise ms**: Starts at 5. Goes from 0 to 2000.
- **Fall ms**: Starts at 250. Goes from 1 to 5000.
- **Held level**: 0 = a short pulse even if the key stays down. Starts at 0. Goes from 0 to 1.
- **Fade out ms**: Fade-out time after the key is released. Starts at 150. Goes from 1 to 5000.
- **Velocity**: Harder notes give bigger pulses. A switch, on to start with.
- **From**: Starts at 0. At least -1000000.
- **To**: Starts at 1. At least -1000000.

## Wires in

- [MIDI](https://github.com/GustafMos/rsmps/wiki/Notes-MIDI-wire) _(optional)_: Musical notes (MIDI).

## Wires out

- [Pulse](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Beat Detector](https://github.com/GustafMos/rsmps/wiki/Beat-Detector)
- [MIDI to Numbers](https://github.com/GustafMos/rsmps/wiki/MIDI-to-Numbers)
- [LFO](https://github.com/GustafMos/rsmps/wiki/LFO)
