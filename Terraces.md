Turns smooth slopes into a staircase of flat ledges.

| | |
| --- | --- |
| Family | Terrain |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.74.4](https://github.com/GustafMos/rsmps/releases/tag/v0.74.4) (2026-12-05) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a terrain into Terrain and Terraces’ Terrain into Terrain 3D.
2. Steps sets how many ledges there are from bottom to top; Sharpness makes them crisp or soft.

## Needs to be wired

- **Terrain** _(needed)_: The land to cut into steps.

## In more detail

Cuts the slopes into flat steps, like rice terraces, mesas or layered rock.

## Settings

- **Steps**: How many ledges from the lowest ground to the highest peak. Starts at 8. Goes from 1 to 60, whole numbers only.
- **Sharpness**: 0 = gentle bumps, 1 = flat ledges with steep walls. Starts at 0.7. Goes from 0 to 1.

## Wires in

- [Terrain](https://github.com/GustafMos/rsmps/wiki/Landscape-wire) _(needed)_: A landscape height map.

## Wires out

- [Terrain](https://github.com/GustafMos/rsmps/wiki/Landscape-wire): A landscape height map.
- [Preview](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Mountains](https://github.com/GustafMos/rsmps/wiki/Mountains)
- [Crumble](https://github.com/GustafMos/rsmps/wiki/Crumble)
- [Terrain 3D](https://github.com/GustafMos/rsmps/wiki/Terrain-3D)
