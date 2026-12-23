Nudges every point by a small random amount, so a clean shape looks rough or scattered.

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
2. Raise Amount until it looks as rough as you like. It is in scene units.
3. Turn on Every frame to make the points tremble. It repeats every loop.
4. Change Seed for a different shake.

## In more detail

Shakes every point a little, in a random direction. Turn on Every frame to make them tremble.

## Settings

- **Amount**: How far each point may move, in scene units. Starts at 0.1. Goes from 0 to 20.
- **Seed**: A different number gives a different shake. Starts at 1. Goes from 0 to 9999, whole numbers only.
- **Only selected**: On: only points picked with Group Points are changed (a soft pick changes them less). The others stay exactly as they are. A switch, off to start with.
- **Selection name** _(advanced)_: Which pick to use, when you made more than one with Group Points. Normally leave it as it is. Text, starting as "selected".
- **Every frame**: Off: one fixed shake. On: the shake keeps changing and repeats every loop. A switch, off to start with.

## Wires in

- [Points](https://github.com/GustafMos/rsmps/wiki/Points-wire) _(needed)_: A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.

## Wires out

- [Points](https://github.com/GustafMos/rsmps/wiki/Points-wire): A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.

## Connect next

- [Noise Move](https://github.com/GustafMos/rsmps/wiki/Noise-Move)
- [Attractor](https://github.com/GustafMos/rsmps/wiki/Attractor)
