Each point is pulled toward the average of the points around it. Rough, jittery points become even.

| | |
| --- | --- |
| Family | Points |
| Added in | [0.90.0-beta.12](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.12) (2026-12-12) |
| Last updated | [0.90.0-beta.12](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.12) (2026-12-12) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire any points into Points. Smooth picks Places first: bumps in the cloud are ironed out.
2. Strength is how far each step goes, and Times is how many steps. More of either smooths more. Places ease toward the surface without bunching up (Advanced: Keep spread out).
3. Switch Smooth to Colors or Sizes to blur those between neighbours, or Your own value and type its name.
4. Tick Only selected to smooth only points picked with Group Points. Advanced: Reach sets how far a neighbour can be (0 works it out).

## Needs to be wired

- **Points** _(needed)_: Wire Points in (for example from To Points).

## In more detail

Evens out the points: each one moves toward the average of its neighbours. Smooth the places (relax a rough cloud), the colors, the sizes, or a value of your own.

## Settings

- **Smooth**: Choices: Places; Colors; Sizes; Your own value. Starts as Places.
- **Name**: The name of the value to smooth. Text, starting as "mine".
- **Strength**: 0 = nothing changes. 1 = each step moves a point all the way to the average of its neighbours. Starts at 0.5. Goes from 0 to 1.
- **Times**: How many steps. More = smoother. Starts at 3. Goes from 0 to 100, whole numbers only.
- **Reach** _(advanced)_: How far a neighbour can be, in scene units. 0 = worked out from how the points are spread. Starts at 0. Goes from 0 to 1000.
- **Neighbours** _(advanced)_: How many nearby points are averaged. Starts at 8. Goes from 1 to 16, whole numbers only.
- **Keep spread out** _(advanced)_: On: places only ease toward or away from the surface, so points do not bunch up. Off: they slide freely toward their neighbours' middle and gather in clumps. A switch, on to start with.
- **Only selected**: On: only points picked with Group Points are changed (a soft pick changes them less). The others stay exactly as they are. A switch, off to start with.
- **Selection name** _(advanced)_: Which pick to use, when you made more than one with Group Points. Normally leave it as it is. Text, starting as "selected".

## Wires in

- [Points](https://github.com/GustafMos/rsmps/wiki/Points-wire) _(needed)_: A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.

## Wires out

- [Points](https://github.com/GustafMos/rsmps/wiki/Points-wire): A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.

## Connect next

- [Jitter](https://github.com/GustafMos/rsmps/wiki/Jitter)
- [Group Points](https://github.com/GustafMos/rsmps/wiki/Group-Points)
- [Attribute Transfer](https://github.com/GustafMos/rsmps/wiki/Attribute-Transfer)
- [Fuse Points](https://github.com/GustafMos/rsmps/wiki/Fuse-Points)
