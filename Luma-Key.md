Selects pixels whose brightness (or another channel) lies between a low and a high value, with soft edges.

| | |
| --- | --- |
| Family | Mask |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image.
2. Change Channel, Low and High in the panel until it does what you want.
3. Use the Mask output: wire it into the Mask socket of an effect to limit where it works.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## Settings

- **Channel**: Choices: Luma; Lightness; Saturation; Red; Green; Blue. Starts as Luma.
- **Low**: Starts at 0.5. Goes from 0 to 1.
- **High**: Starts at 1. Goes from 0 to 1.
- **Softness**: Starts at 0.05. Goes from 0 to 0.5.
- **Invert**: A switch, off to start with.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).

## Wires out

- [Mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).

## Connect next

- [HSL Qualifier](https://github.com/GustafMos/rsmps/wiki/HSL-Qualifier)
- [Chroma Key](https://github.com/GustafMos/rsmps/wiki/Chroma-Key)
- [Mask Levels](https://github.com/GustafMos/rsmps/wiki/Mask-Levels)
