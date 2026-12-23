Puts a copy of a 3D model on every point of a cloud, so one cone becomes a field of spikes.

| | |
| --- | --- |
| Family | Points |
| Added in | [0.90.0-beta.12](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.12) (2026-12-12) |
| Last updated | [0.90.0-beta.12](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.12) (2026-12-12) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire Points in (for example from To Points). You see a small cube on every point straight away.
2. Wire a 3D Model into 3D Model to copy it instead of the cubes. Use + add shape to mix several.
3. Size and Point the copies set how big the copies are and which way they face.
4. Wire the 3D Model output into a 3D Scene. Up to 100,000 copies; tick Only selected to use points picked with Group Points.

## Needs to be wired

- **Points** _(needed)_: Wire Points in (for example from To Points).

## In more detail

Puts a copy of a 3D model on every point: trees on a hill of points, spikes on a ball, a cube on each dot. Each copy is sized by its point and turned the way the point faces. Wire several models to mix them.

## Settings

- **Size**: 1 = each copy is as big as its point (or just under the gap between points). 2 = twice as big. Starts at 1. Goes from 0.05 to 20.
- **Point the copies**: Choices: The way the point faces; All upright; Any way at random. Starts as The way the point faces.
- **Use point colours**: On: each copy takes the colour of its point (when the points have colours). A switch, on to start with.
- **Only selected**: On: only points picked with Group Points are changed (a soft pick changes them less). The others stay exactly as they are. A switch, off to start with.
- **Selection name** _(advanced)_: Which pick to use, when you made more than one with Group Points. Normally leave it as it is. Text, starting as "selected".
- **Which shape** _(advanced)_: Only when several shapes are wired. Points that carry a "variant" value use it instead. Choices: Random; In turn. Starts as Random.
- **Sits by its** _(advanced)_: Choices: Middle; Bottom. Starts as Middle.
- **Size spread** _(advanced)_: 0 = all the same. 0.5 = each copy up to half bigger or smaller. Starts at 0. Goes from 0 to 1.
- **Turn spread** _(advanced)_: Degrees each copy may spin about its own direction. Starts at 0. Goes from 0 to 180.
- **Seed** _(advanced)_: Starts at 1. Goes from 0 to 9999, whole numbers only.

## Wires in

- [Points](https://github.com/GustafMos/rsmps/wiki/Points-wire) _(needed)_: A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.
- [3D Model](https://github.com/GustafMos/rsmps/wiki/3D-model-wire) _(optional)_: A real 3D model made of meshes. Takes several wires.

## Wires out

- [3D Model](https://github.com/GustafMos/rsmps/wiki/3D-model-wire): A real 3D model made of meshes.
- [Picture](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [To Points](https://github.com/GustafMos/rsmps/wiki/To-Points)
- [Group Points](https://github.com/GustafMos/rsmps/wiki/Group-Points)
- [Scatter on Surface](https://github.com/GustafMos/rsmps/wiki/Scatter-on-Surface)
- [3D Scene](https://github.com/GustafMos/rsmps/wiki/3D-Scene)

## See it working

These templates use it. Open one and press play.

- **Bead Ball** (template): A ball of shiny beads drops, bounces and wobbles like jelly. Change Stiffness on Bouncy jelly.
