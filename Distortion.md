Adds grit: soft or hard clipping, wave folding, or lo-fi bit crushing.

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
2. Change Style, Drive and Bits in the panel until it sounds right.
3. Use the Audio output: wire it into the next sound effect, or into Audio Output to hear it.

## Needs to be wired

- **Audio** _(needed)_: Wire a sound here.

## Settings

- **Style**: Choices: Soft clip; Hard clip; Wavefold; Bit crush. Starts as Soft clip.
- **Drive**: Starts at 12 dB. Goes from 0 to 48.
- **Bits**: Starts at 8. Goes from 1 to 16, whole numbers only.
- **Downsample**: Starts at 1. Goes from 1 to 32, whole numbers only.
- **Tone**: Dark to bright. Starts at 1. Goes from 0 to 1.
- **Output level**: Starts at -6 dB. Goes from -36 to 12.
- **Mix**: Starts at 1. Goes from 0 to 1.

## Wires in

- [Audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire) _(needed)_: Sound.

## Wires out

- [Audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire): Sound.

## Connect next

- [Limiter](https://github.com/GustafMos/rsmps/wiki/Limiter)
