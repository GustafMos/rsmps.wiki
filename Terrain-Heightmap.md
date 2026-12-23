Turns the land into a grey picture of its heights that you can export like any other picture.

| | |
| --- | --- |
| Family | Terrain |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.74.4](https://github.com/GustafMos/rsmps/releases/tag/v0.74.4) (2026-12-05) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a terrain into Terrain. The viewer shows the height picture.
2. Wire Picture into an Output to save it. Lowest and Highest set which heights become black and white.

## Needs to be wired

- **Terrain** _(needed)_: The land to turn into a picture.

## In more detail

The terrain as a black-and-white picture (black = lowest, white = highest), to export or to use in other 3D programs and game engines.

## Settings

- **Lowest**: This height and below is black. Starts at 0. Goes from -1 to 2.
- **Highest**: This height and above is white. Starts at 1. Goes from -1 to 2.

## Wires in

- [Terrain](https://github.com/GustafMos/rsmps/wiki/Landscape-wire) _(needed)_: A landscape height map.

## Wires out

- [Picture](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Image to Terrain](https://github.com/GustafMos/rsmps/wiki/Image-to-Terrain)
- [Terrain 3D](https://github.com/GustafMos/rsmps/wiki/Terrain-3D)
