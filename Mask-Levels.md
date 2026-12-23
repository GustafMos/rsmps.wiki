Adjusts the contrast of a mask (black/white point, gamma) or turns it into a hard/soft threshold.

| | |
| --- | --- |
| Family | Mask |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a mask into Mask.
2. Change Mode, Black point and White point in the panel until it does what you want.
3. Use the Mask output: wire it into the Mask socket of an effect to limit where it works.

## Needs to be wired

- **Mask** _(needed)_: Wire a mask here.

## Settings

- **Mode**: Choices: Levels; Threshold. Starts as Levels.
- **Black point**: Starts at 0. Goes from 0 to 1.
- **White point**: Starts at 1. Goes from 0 to 1.
- **Gamma**: Starts at 1. Goes from 0.1 to 4.
- **Threshold**: Starts at 0.5. Goes from 0 to 1.
- **Softness**: Starts at 0. Goes from 0 to 1.

## Wires in

- [Mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire) _(needed)_: A black and white picture that says where an effect applies (white = yes).

## Wires out

- [Mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).

## Connect next

- [Gradient Mask](https://github.com/GustafMos/rsmps/wiki/Gradient-Mask)
- [Luma Key](https://github.com/GustafMos/rsmps/wiki/Luma-Key)
- [Feather Mask](https://github.com/GustafMos/rsmps/wiki/Feather-Mask)
