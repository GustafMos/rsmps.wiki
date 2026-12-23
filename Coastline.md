Chooses a sea level and shapes the land where it meets the water into beaches and cliffs. It also makes the sea itself, at exactly that level.

| | |
| --- | --- |
| Family | Terrain |
| Added in | [0.74.4](https://github.com/GustafMos/rsmps/releases/tag/v0.74.4) (2026-12-05) |
| Last updated | [0.74.4](https://github.com/GustafMos/rsmps/releases/tag/v0.74.4) (2026-12-05) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a terrain (Mountains is a good start) into Terrain. The viewer shows the sea in blue and the beaches in sand.
2. Move Sea level up to flood more land, down for a drier world. Beach width sets how far the beaches reach inland. Wave wear sets how much the waves change the shore: 0 leaves the land alone.
3. Wire Terrain into Terrain 3D, and Water into Terrain 3D’s Water, to see the sea in 3D. If you change Terrain 3D’s Height or Move Y, give Coastline the same numbers under Advanced so the sea stays at the right level.
4. Putting two lands side by side (Move X 0 and 1)? Tick Seamless edges under Advanced so the result carries across the edge without a seam. Very big lands (Ultra, Huge) always do this.

## Needs to be wired

- **Terrain** _(needed)_: The land that meets the sea, e.g. from Mountains.

## In more detail

Floods the low ground with sea and lets the waves shape the shore: soft sandy beaches where the land is low, cliffs where it is high, and a smooth sea floor. Also gives the sea for Terrain 3D.

## Settings

- **Sea level**: How high the sea stands. Everything lower is under water: 0 = dry, 1 = only the highest peaks stay dry. Starts at 0.3. Goes from 0 to 1.
- **Beach width**: How far the gentle beaches reach inland from the water. Where the land is higher than that, it ends in a cliff. Starts at 0.5. Goes from 0 to 1.
- **Wave wear** _(advanced)_: How much the waves change the shore. 0 = the land stays exactly as it is, 1 = fully worn beaches, cliffs and a smooth sea floor. Starts at 0.8. Goes from 0 to 1.
- **Sea depth** _(advanced)_: How deep the sea floor goes a little way out from the shore. Starts at 0.5. Goes from 0.02 to 1.
- **Cliff steepness** _(advanced)_: 0 = slopes behind the beach, 1 = near vertical cliffs. Starts at 0.6. Goes from 0 to 1.
- **Terrain 3D Height** _(advanced)_: The Height you use in Terrain 3D (default 1.5). Only used to place the sea at the right level there. Starts at 1.5. Goes from 0.01 to 20.
- **Terrain 3D Move Y** _(advanced)_: The Move Y you use in Terrain 3D (default 0). Only used to place the sea at the right level there. Starts at 0. Goes from -20 to 20.
- **Seamless edges** _(advanced)_: Turn on when this land sits next to another chunk (Move X 1, Move Y 1 ...): the result then carries across the edge with no seam. Takes about 4 to 9 times longer. Very big lands do it automatically. A switch, off to start with.

## Wires in

- [Terrain](https://github.com/GustafMos/rsmps/wiki/Landscape-wire) _(needed)_: A landscape height map.

## Wires out

- [Terrain](https://github.com/GustafMos/rsmps/wiki/Landscape-wire): A landscape height map.
- [Preview](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Sea](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).
- [Water](https://github.com/GustafMos/rsmps/wiki/Water-wire): A water surface: its level, waves and tint.
- [Beach](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).

## Connect next

- [Mountains](https://github.com/GustafMos/rsmps/wiki/Mountains)
- [Terrain 3D](https://github.com/GustafMos/rsmps/wiki/Terrain-3D)
- [Lakes](https://github.com/GustafMos/rsmps/wiki/Lakes)
- [Water Surface](https://github.com/GustafMos/rsmps/wiki/Water-Surface)

## See it working

These templates use it. Open one and press play.

- **Ice-age mountains by the sea** (template): Mountains carved by glaciers, with snow on the heights, a sandy coast and a sea. Change the Seed on Mountains for another land, or move Sea level and Snow line.
