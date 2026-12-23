Lets rain wear the land down over time: sharp gullies on the slopes, wider valleys, and flat soil where the water slows.

| | |
| --- | --- |
| Family | Terrain |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.74.4](https://github.com/GustafMos/rsmps/releases/tag/v0.74.4) (2026-12-05) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a terrain (Mountains is a good start) into Terrain, and Erosion’s Terrain into Terrain 3D.
2. Raise Time to let the rain work longer; Strength makes each stream dig deeper. Rain sets how wet the land is: little rain gives fine gullies, a lot gives big river valleys.
3. Tick Advanced settings for three extra pictures you can wire onward: Flow (where the water ran, rivers are bright), Wear (where soil was taken away) and Deposit (where it piled up). Use them to paint rivers, mud or grass.
4. Putting two lands side by side (Move X 0 and 1)? Tick Seamless edges under Advanced so the erosion carries across the edge without a seam. Very big lands (Ultra, Huge) always do this.

## Needs to be wired

- **Terrain** _(needed)_: The land to wear down, e.g. from Mountains.

## In more detail

Rain runs down the land and carves gullies and river valleys, then drops the soil it carried in soft fans at the bottom. Makes any terrain look old and real.

## Settings

- **Time**: How long the rain works on the land. Longer is slower to calculate, especially at high Detail. Starts at 0.5. Goes from 0 to 1.
- **Strength**: How deep each stream digs. 0 = the land hardly changes. Starts at 0.5. Goes from 0 to 1.
- **Rain**: Little rain: fine gullies on the slopes. Lots of rain: big river valleys. Starts at 0.5. Goes from 0 to 1.
- **Seamless edges** _(advanced)_: Turn on when this land sits next to another chunk (Move X 1, Move Y 1 ...): the erosion then carries across the edge with no seam. Takes about 4 to 9 times longer. Very big lands do it automatically. A switch, off to start with.

## Wires in

- [Terrain](https://github.com/GustafMos/rsmps/wiki/Landscape-wire) _(needed)_: A landscape height map.

## Wires out

- [Terrain](https://github.com/GustafMos/rsmps/wiki/Landscape-wire): A landscape height map.
- [Preview](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Flow](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).
- [Wear](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).
- [Deposit](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).

## Connect next

- [Mountains](https://github.com/GustafMos/rsmps/wiki/Mountains)
- [Terrain 3D](https://github.com/GustafMos/rsmps/wiki/Terrain-3D)
- [Crumble](https://github.com/GustafMos/rsmps/wiki/Crumble)

## See it working

These templates use it. Open one and press play.

- **Mountain from a model** (template): A rock is pressed into rolling hills like a stamp, then rain weathers it into a mountain. Swap the Rock for any 3D shape, or move and size it on Terrain Stamp.
