Adjusts how high the land is, without changing its shape from above.

| | |
| --- | --- |
| Family | Terrain |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.74.4](https://github.com/GustafMos/rsmps/releases/tag/v0.74.4) (2026-12-05) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a terrain into Terrain and this node’s Terrain onward.
2. Height makes everything taller or flatter. Raise lifts or sinks the whole land.
3. Flat valleys fills the low ground flat (good with water); Cut peaks flattens the tops into plateaus.

## Needs to be wired

- **Terrain** _(needed)_: The land to adjust.

## In more detail

Changes the heights of the land: taller or flatter, raised or sunk, valleys filled flat, peaks cut off, or turned upside down.

## Settings

- **Height**: 1 = unchanged, 2 = twice as tall, 0.5 = half as tall. Starts at 1. Goes from 0 to 4.
- **Raise**: Lifts (or with minus, sinks) the whole land. Starts at 0. Goes from -1 to 1.
- **Flat valleys**: Everything lower than this is filled flat. 0 = off. Starts at 0. Goes from 0 to 1.
- **Cut peaks**: Everything higher than this is cut flat. 1 = off. Starts at 1. Goes from 0 to 1.
- **Upside down**: Peaks become pits and valleys become ridges. A switch, off to start with.

## Wires in

- [Terrain](https://github.com/GustafMos/rsmps/wiki/Landscape-wire) _(needed)_: A landscape height map.

## Wires out

- [Terrain](https://github.com/GustafMos/rsmps/wiki/Landscape-wire): A landscape height map.
- [Preview](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Terraces](https://github.com/GustafMos/rsmps/wiki/Terraces)
- [Combine Terrains](https://github.com/GustafMos/rsmps/wiki/Combine-Terrains)
- [Terrain 3D](https://github.com/GustafMos/rsmps/wiki/Terrain-3D)
