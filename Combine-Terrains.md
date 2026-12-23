Joins two pieces of land into one, for example a volcano standing in rolling hills.

| | |
| --- | --- |
| Family | Terrain |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.74.4](https://github.com/GustafMos/rsmps/releases/tag/v0.74.4) (2026-12-05) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire the main land into Base and the land to add into Add.
2. Pick how they join: Add on top, Highest wins, Lowest wins, Blend, Dig out or Multiply. Amount sets how much of the second one shows.
3. Optional: wire a mask (Height Mask, Slope Mask or any mask) into Where to use the second land only in the white parts.

## Needs to be wired

- **Base** _(needed)_: The main land.
- **Add** _(needed)_: The land to join onto it.

## In more detail

Puts two terrains together: one on top of the other, the higher of the two, a blend, or one dug out of the other. A mask can limit where the second one goes.

## Settings

- **Join**: Choices: Add on top; Highest wins; Lowest wins; Blend; Dig out; Multiply. Starts as Add on top.
- **Amount**: How strong the second land is. In Blend: 0 = only Base, 1 = only Add. Starts at 0.5. Goes from 0 to 2.

## Wires in

- [Base](https://github.com/GustafMos/rsmps/wiki/Landscape-wire) _(needed)_: A landscape height map.
- [Add](https://github.com/GustafMos/rsmps/wiki/Landscape-wire) _(needed)_: A landscape height map.
- [Where](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire) _(optional)_: A black and white picture that says where an effect applies (white = yes).

## Wires out

- [Terrain](https://github.com/GustafMos/rsmps/wiki/Landscape-wire): A landscape height map.
- [Preview](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Terrain Shape](https://github.com/GustafMos/rsmps/wiki/Terrain-Shape)
- [Height Mask](https://github.com/GustafMos/rsmps/wiki/Height-Mask)
- [Terrain 3D](https://github.com/GustafMos/rsmps/wiki/Terrain-3D)
