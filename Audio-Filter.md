Removes highs (low-pass), lows (high-pass), everything but a band, or one band (notch). Can sweep automatically.

| | |
| --- | --- |
| Family | Audio Effects |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.90.0-beta.24](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.24) (2026-12-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a sound into Audio.
2. Change Type, Cutoff and Resonance in the panel until it sounds right. Resonance: The filter Q.
3. Use the Audio output: wire it into the next sound effect, or into Audio Output to hear it.

## Needs to be wired

- **Audio** _(needed)_: Wire a sound here.

## Settings

- **Type**: Choices: Low-pass; High-pass; Band-pass; Notch. Starts as Low-pass.
- **Cutoff**: Starts at 1000 Hz. Goes from 20 to 20000.
- **Resonance**: The filter Q. Starts at 0.707. Goes from 0.1 to 20.
- **Mod depth**: Starts at 0. Goes from 0 to 4.
- **Mod rate**: Starts at 1 cycles per loop, or per second (the unit button). Goes from 0 to 64, whole numbers only.
- **Mix**: Starts at 1. Goes from 0 to 1.

## Wires in

- [Audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire) _(needed)_: Sound.

## Wires out

- [Audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire): Sound.

## Connect next

- [Delay](https://github.com/GustafMos/rsmps/wiki/Delay)
- [Flanger](https://github.com/GustafMos/rsmps/wiki/Flanger)
- [Tremolo](https://github.com/GustafMos/rsmps/wiki/Tremolo)
