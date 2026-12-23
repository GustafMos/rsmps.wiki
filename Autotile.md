Builds a full terrain tileset from five source pieces drawn in a row: the 47-tile "blob" set or the 16-tile edge set.

| | |
| --- | --- |
| Family | Pixel Art |
| Added in | [0.7.0](https://github.com/GustafMos/rsmps/releases/tag/v0.7.0) (2026-11-17) |
| Last updated | [0.90.0-beta.55](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.55) (2026-12-23) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Pieces.
2. Change Input, Tileset and Tile size in the panel until it looks right. Input: Five equal squares in one row: center, edge, outer corner, inner corner, single.
3. Its outputs are Tileset, Tiles and Columns: wire the ones you need into the nodes that use them.

## Needs to be wired

- **Pieces** _(needed)_: Wire a picture here.

## In more detail

Builds a full terrain tileset from five source pieces drawn in a row (center, edge, outer corner, inner corner, single): the 47-tile "blob" set or the 16-tile edge set, laid out in a documented grid. Every tile is put together from quarter tiles of the pieces, turned by whole quarter turns, so the pieces must be drawn with the edge on top and the corners at the top left. Pair it with Tilemap to paint a terrain picture from a mask.

## Settings

- **Input**: Five equal squares in one row: center, edge, outer corner, inner corner, single. Choices: From 5 pieces. Starts as From 5 pieces.
- **Tileset**: 47: every combination of 8 neighbors that looks different, 8 columns x 6 rows in ascending mask order. 16: the four edges only, 4 x 4, tile number = N + 2 E + 4 S + 8 W. Choices: 47 tile blob; 16 tile edge. Starts as 47 tile blob.
- **Tile size**: Art pixels per tile. 0 = the height of the pieces picture. Starts at 0 pixels. Goes from 0 to 1024, whole numbers only.
- **Spacing**: Empty pixels between tiles in the output. Starts at 0 pixels. Goes from 0 to 32, whole numbers only.

## Wires in

- [Pieces](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).

## Wires out

- [Tileset](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Tiles](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Columns](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Tilemap](https://github.com/GustafMos/rsmps/wiki/Tilemap)
- [Make Tileable](https://github.com/GustafMos/rsmps/wiki/Make-Tileable)
- [Pixel Outline](https://github.com/GustafMos/rsmps/wiki/Pixel-Outline)
