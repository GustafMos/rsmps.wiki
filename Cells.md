A grid of blocks where a few are lit and the rest are dark, re-rolled every few frames. It picks random patches of the picture.

| | |
| --- | --- |
| Family | Generate |
| Added in | [0.90.0-beta.20](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.20) (2026-12-14) |
| Last updated | [0.90.0-beta.45](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.45) (2026-12-22) |
| Used in | 2 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it: you already see a few white blocks on black. It needs no wires.
2. Wire its Mask output into the Mask socket of an effect (open "Only affect" on the effect): only the lit blocks are changed.
3. Use Block size for bigger or smaller blocks and Lit for how many are on.
4. Tick Random gray to light blocks to different strengths. Set Change every to 0 to keep the same blocks.

## In more detail

A black picture with a few white blocks scattered over it, in a grid. Which blocks are lit changes every few frames. Wire the Mask output into the Mask socket of any effect (for example Pixelate) and only the lit blocks get the effect.

## Settings

- **Block size**: Starts at 16 pixels. Goes from 2 to 512, whole numbers only.
- **Lit**: The share of blocks that are on. 0.1 = one block in ten. Starts at 0.1. Goes from 0 to 1.
- **Random gray**: Lit blocks get different grays instead of all being white. A switch, off to start with.
- **Change every**: Frames between new random blocks. 0 = never change. Starts at 3. Goes from 0 to 240, whole numbers only.
- **Seed**: Change it for another pattern. Starts at 1. Goes from 0 to 99999, whole numbers only.

## Wires in

- [Size from](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).

## Connect next

- [Bands](https://github.com/GustafMos/rsmps/wiki/Bands)
- [Shift](https://github.com/GustafMos/rsmps/wiki/Shift)
- [Pixelate](https://github.com/GustafMos/rsmps/wiki/Pixelate)
- [Random Bursts](https://github.com/GustafMos/rsmps/wiki/Random-Bursts)

## See it working

These templates use it. Open one and press play.

- **Build your own glitch** (template): A glitch made from small parts: split the colors, tear rows, pixelate patches, and let random bursts switch it on and off. Follow the numbers 1 to 5.
