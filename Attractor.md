Moves every point part of the way toward a spot you pick. Wire a path to pull toward the path instead.

| | |
| --- | --- |
| Family | Points |
| Added in | [0.90.0-beta.1](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.1) (2026-12-10) |
| Last updated | [0.90.0-beta.45](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.45) (2026-12-22) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire any points (or a 3D model, path or terrain) into Points.
2. Set Position to where they should be pulled. Strength 1 puts them right on it, 0.5 half way.
3. Set Reach to pull only points that are near. 0 pulls all of them.
4. Optional: wire a Path into Path to pull toward its nearest point instead.

## In more detail

Pulls points toward a position, or toward the nearest spot on a path.

## Settings

- **Position X**: Starts at 1.5. Goes from -100 to 100.
- **Position Y**: Starts at 0. Goes from -100 to 100.
- **Position Z**: Starts at 0. Goes from -100 to 100.
- **Strength**: 0 = no pull, 1 = every point lands on the spot. Starts at 0.5. Goes from 0 to 1.
- **Only selected**: On: only points picked with Group Points are changed (a soft pick changes them less). The others stay exactly as they are. A switch, off to start with.
- **Selection name** _(advanced)_: Which pick to use, when you made more than one with Group Points. Normally leave it as it is. Text, starting as "selected".
- **Reach**: Only points closer than this are pulled, the nearest the most. 0 = all points. Starts at 0. Goes from 0 to 100.

## Wires in

- [Points](https://github.com/GustafMos/rsmps/wiki/Points-wire) _(needed)_: A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.
- [Pull toward a path](https://github.com/GustafMos/rsmps/wiki/Path-wire) _(optional)_: A curve or route through space (drawn on the picture or a 3D path) that things can follow.

## Wires out

- [Points](https://github.com/GustafMos/rsmps/wiki/Points-wire): A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.

## Connect next

- [Noise Move](https://github.com/GustafMos/rsmps/wiki/Noise-Move)
- [Jitter](https://github.com/GustafMos/rsmps/wiki/Jitter)
