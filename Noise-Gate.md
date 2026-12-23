Silences quiet parts, like hiss between words or notes.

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
2. Change Threshold, Range and Attack ms in the panel until it sounds right. Range: How far the signal is reduced while the gate is closed.
3. Use the Audio output: wire it into the next sound effect, or into Audio Output to hear it.

## Needs to be wired

- **Audio** _(needed)_: Wire a sound here.

## Settings

- **Threshold**: Starts at -45 dB. Goes from -90 to 0.
- **Range**: How far the signal is reduced while the gate is closed. Starts at 60 dB. Goes from 0 to 90.
- **Attack ms**: Starts at 2. Goes from 0.1 to 100.
- **Hold ms**: Starts at 40. Goes from 0 to 500.
- **Release ms**: Starts at 120. Goes from 5 to 2000.

## Wires in

- [Audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire) _(needed)_: Sound.

## Wires out

- [Audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire): Sound.
