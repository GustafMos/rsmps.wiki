Paints a terrain picture from a mask: white = terrain.

| | |
| --- | --- |
| Family | Pixel Art |
| Added in | [0.7.0](https://github.com/GustafMos/rsmps/releases/tag/v0.7.0) (2026-11-17) |
| Last updated | [0.7.1](https://github.com/GustafMos/rsmps/releases/tag/v0.7.1) (2026-11-17) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Terrain and a picture into Tileset.
2. Change Tileset, Mask cell and Tile size in the panel until it looks right. Tileset: The layout of the wired tileset: the one Autotile writes.
3. Its outputs are Image, Cells X and Cells Y: wire the ones you need into the nodes that use them.

## Needs to be wired

- **Terrain** _(needed)_: Wire a picture here.
- **Tileset** _(needed)_: Wire a picture here.

## In more detail

Paints a terrain picture from a mask: white = terrain. The mask is cut into square map cells; for each terrain cell the eight neighbors give a bitmask, the bitmask picks a tile of the tileset (as made by Autotile: 47 blob or 16 edge layout) and that tile is drawn. A blobby mask becomes a properly edged terrain.

## Settings

- **Tileset**: The layout of the wired tileset: the one Autotile writes. Choices: 47 tile blob; 16 tile edge. Starts as 47 tile blob.
- **Mask cell**: Pixels of the mask per map cell. 1 = every mask pixel is one tile (draw the map at tile resolution); 16 = a 256 pixel mask makes a 16 x 16 map. Starts at 1 pixels. Goes from 1 to 512, whole numbers only.
- **Tile size**: Art pixels per tile in the tileset. 0 = worked out from the tileset width and its layout. Starts at 0 pixels. Goes from 0 to 1024, whole numbers only.
- **Spacing**: Empty pixels between tiles in the tileset. Starts at 0 pixels. Goes from 0 to 32, whole numbers only.
- **Outside map**: What counts as the neighbor past the map border: terrain makes the border cells continue off the picture without an edge. Choices: Empty; Terrain. Starts as Empty.
- **Cutoff**: A map cell is terrain when its mask brightness is above this. Starts at 0.5. Goes from 0.01 to 0.99.

## Wires in

- [Terrain](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [Tileset](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Cells X](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Cells Y](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Autotile](https://github.com/GustafMos/rsmps/wiki/Autotile)
- [Drop Shadow](https://github.com/GustafMos/rsmps/wiki/Drop-Shadow)
