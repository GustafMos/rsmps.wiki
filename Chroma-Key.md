Chroma key: removes one chosen color (green screen, flat sprite background). Output is a matte, 1 = keep. For picking a range of hues, see HSL Qualifier or Color Range.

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
2. Change Key color, Tolerance and Softness in the panel until it does what you want. Key color: Wire a picture of the empty backdrop (a clean plate) to compare each pixel with the picture at the same spot.
3. Use the Matte output: wire it into the Mask socket of an effect to limit where it works.

## Needs to be wired

- **Image** _(needed)_: Wire a picture here.

## Settings

- **Key color**: Wire a picture of the empty backdrop (a clean plate) to compare each pixel with the picture at the same spot. A color, starting at #00b340.
- **Tolerance**: Distance in OKLab that is fully keyed out. Starts at 0.16. Goes from 0 to 1.
- **Softness**: Extra distance over which the matte fades in. Starts at 0.1. Goes from 0 to 1.
- **Luma weight**: Lower values key shadows and highlights of the color too. Starts at 0.4. Goes from 0 to 1.
- **Invert key**: Select everything but the key color. A switch, off to start with.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).

## Wires out

- [Matte](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).

## Connect next

- [HSL Qualifier](https://github.com/GustafMos/rsmps/wiki/HSL-Qualifier)
- [Despill](https://github.com/GustafMos/rsmps/wiki/Despill)
- [Subject Mask](https://github.com/GustafMos/rsmps/wiki/Subject-Mask)
