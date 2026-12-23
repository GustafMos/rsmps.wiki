Evens out loud and quiet parts. Anything over the threshold is turned down by the ratio.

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
2. You can also wire a sound into Sidechain.
3. Change Threshold, Ratio and Attack ms in the panel until it sounds right.
4. Use the Audio output: wire it into the next sound effect, or into Audio Output to hear it.

## Needs to be wired

- **Audio** _(needed)_: Wire a sound here.

## Settings

- **Threshold**: Starts at -18 dB. Goes from -60 to 0.
- **Ratio**: Starts at 4. Goes from 1 to 20.
- **Attack ms**: Starts at 10. Goes from 0.1 to 200.
- **Release ms**: Starts at 120. Goes from 5 to 2000.
- **Knee**: Starts at 6 dB. Goes from 0 to 24.
- **Makeup gain**: Starts at 0 dB. Goes from 0 to 24.
- **Detection**: Choices: Average RMS; Peak. Starts as Average RMS.
- **Mix**: Parallel compression: how much dry signal is blended back in. Starts at 1. Goes from 0 to 1.

## Wires in

- [Audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire) _(needed)_: Sound.
- [Sidechain](https://github.com/GustafMos/rsmps/wiki/Sound-wire) _(optional)_: Sound.

## Wires out

- [Audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire): Sound.

## Connect next

- [Gain & Pan](https://github.com/GustafMos/rsmps/wiki/Gain-and-Pan)
