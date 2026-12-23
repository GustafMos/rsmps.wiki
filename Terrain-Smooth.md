Makes the land softer and rounder.

| | |
| --- | --- |
| Family | Terrain |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a terrain into Terrain and this node’s Terrain onward.
2. Raise Amount for softer, rounder land.

## Needs to be wired

- **Terrain** _(needed)_: The land to soften.

## In more detail

Softens the land: takes away small bumps and sharp edges, like snow or time smoothing it over.

## Settings

- **Amount**: 0 = unchanged, 1 = very soft. Starts at 0.3. Goes from 0 to 1.

## Wires in

- [Terrain](https://github.com/GustafMos/rsmps/wiki/Landscape-wire) _(needed)_: A landscape height map.

## Wires out

- [Terrain](https://github.com/GustafMos/rsmps/wiki/Landscape-wire): A landscape height map.
- [Preview](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Crumble](https://github.com/GustafMos/rsmps/wiki/Crumble)
- [Erosion](https://github.com/GustafMos/rsmps/wiki/Erosion)
- [Terrain 3D](https://github.com/GustafMos/rsmps/wiki/Terrain-3D)
