Gives every point a number: how many other points are close by. The picture shows crowded places warm and lonely ones cool.

| | |
| --- | --- |
| Family | Points |
| Added in | [0.90.0-beta.12](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.12) (2026-12-12) |
| Last updated | [0.90.0-beta.12](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.12) (2026-12-12) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire any points into Points. The picture shows the crowded places right away.
2. Reach sets what counts as close (0 works it out for you). A bigger reach counts more points.
3. The count is saved as the value nearby, and a 0 to 1 version as crowded. Use those names in Set Attribute, Group Points (By a value) or Point Expression.
4. The points themselves are not changed, so wire Points on to the next node.

## Needs to be wired

- **Points** _(needed)_: Wire Points in (for example from To Points).

## In more detail

Counts how many other points are close to each point and stores it as a value (nearby), plus a 0 to 1 "crowded". Crowded places show warm, lonely ones cool. Use it to size, color, pick or delete points by how packed they are.

## Settings

- **Reach**: How close counts as nearby, in scene units. 0 = worked out from how the points are spread. Starts at 0. Goes from 0 to 1000.
- **Crowded 0 to 1**: Also store a 0 to 1 value: 1 for the most crowded point, 0 for a lonely one. A switch, on to start with.
- **Value name** _(advanced)_: The name the count is stored under. Normally leave it as it is. Text, starting as "nearby".

## Wires in

- [Points](https://github.com/GustafMos/rsmps/wiki/Points-wire) _(needed)_: A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.

## Wires out

- [Points](https://github.com/GustafMos/rsmps/wiki/Points-wire): A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.
- [Picture](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Group Points](https://github.com/GustafMos/rsmps/wiki/Group-Points)
- [Set Attribute](https://github.com/GustafMos/rsmps/wiki/Set-Attribute)
- [Point Expression](https://github.com/GustafMos/rsmps/wiki/Point-Expression)
- [Smooth Points](https://github.com/GustafMos/rsmps/wiki/Smooth-Points)
