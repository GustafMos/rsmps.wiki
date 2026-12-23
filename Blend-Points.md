Moves every point of one shape toward a point of another shape, so the first shape turns into the second.

| | |
| --- | --- |
| Family | Points |
| Added in | [0.90.0-beta.4](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.4) (2026-12-10) |
| Last updated | [0.90.0-beta.45](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.45) (2026-12-22) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire the shape you start with into From and the shape you end with into To (a 3D model works too).
2. Slide Amount: 0 is the From shape, 1 is the To shape.
3. Press Key on Amount at 0, move later on the timeline, set Amount to 1 and press Key again to animate the change.
4. Neat paths sends neighbours to neighbours. Scattered mixes them up.

## In more detail

Turns one shape of points into another. Wire a shape into From and another into To, then slide Amount from 0 to 1 (or press Key and animate it) and the points travel from the first shape into the second.

## Settings

- **Amount**: 0 = the From shape, 1 = the To shape, in between = on the way. Animate it to morph. Starts at 0.5. Goes from 0 to 1.
- **Paths**: Neat paths: each point goes to a point near it in the other shape. Scattered: points are paired in the order they are stored, so they cross over. Choices: Neat paths; Scattered. Starts as Neat paths.
- **Only selected**: On: only points picked with Group Points are changed (a soft pick changes them less). The others stay exactly as they are. A switch, off to start with.
- **Selection name** _(advanced)_: Which pick to use, when you made more than one with Group Points. Normally leave it as it is. Text, starting as "selected".
- **Ease**: On: the points start and arrive gently. Off: they move at an even pace. A switch, on to start with.

## Wires in

- [From](https://github.com/GustafMos/rsmps/wiki/Points-wire) _(needed)_: A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.
- [To](https://github.com/GustafMos/rsmps/wiki/Points-wire) _(optional)_: A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.

## Wires out

- [Points](https://github.com/GustafMos/rsmps/wiki/Points-wire): A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.

## Connect next

- [To Points](https://github.com/GustafMos/rsmps/wiki/To-Points)
- [Draw Points](https://github.com/GustafMos/rsmps/wiki/Draw-Points)
- [Attractor](https://github.com/GustafMos/rsmps/wiki/Attractor)
