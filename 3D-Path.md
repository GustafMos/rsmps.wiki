Gives you a curve in 3D space to travel along. The picture shows the curve with a dot where it starts and arrows for the direction.

| | |
| --- | --- |
| Family | Curves & Paths |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.90.0-beta.50](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.50) (2026-12-22) |
| Used in | 4 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Pick a shape. The picture shows it from a viewing angle; Size, Height and Tilt reshape it. Points takes your own rows of x, y, z.
2. Wire the Path output into Follow Path (to move an object along it) or Path Camera (to fly a camera along it).
3. Already drew a line with Draw Path? Wire it into Path (the input) and this node lifts it into 3D: Size scales it and Raise lifts it off the ground.
4. Optional: wire a 3D Camera into Camera to see the curve from that viewpoint.

## In more detail

A ready-made curve in 3D space (circle, oval, figure eight, spiral, wave, line, square, or your own points). Shows the curve as a picture with its start and direction, and sends it out as a Path for Follow Path or Path Camera.

## Settings

- **Shape**: Ignored while a drawn path is wired in. Choices: Circle; Oval; Figure eight; Rising spiral; Wave line; Straight line; Rounded square; Points. Starts as Circle.
- **Size**: How wide it is, in scene units. For a drawn path, 4 keeps it as drawn. Starts at 3. Goes from 0.1 to 40.
- **Points**: One point per row: x, y, z in scene units (y is up, z goes away from the camera). Up to 512 points, in the order you travel. Text, starting as "0, 2, 0
0.27, 1, 0
1, 0.27, 0
2, 0, 0
3,…".
- **Closed**: Joins the last point back to the first. A switch, off to start with.
- **Smooth**: 0 = straight lines and corners, 1 = a smooth curve through the points. Starts at 1. Goes from 0 to 1.
- **Height**: Spiral and line: how far they climb. Wave: how tall the waves are. Starts at 1.5. Goes from -20 to 20.
- **Turns**: Spiral: how many turns. Wave: how many waves. Starts at 3. Goes from 0.25 to 20.
- **Tilt**: Leans the whole curve forward or back. Starts at 0 degrees. Goes from -90 to 90.
- **Raise**: Lifts the whole curve up (also lifts a drawn path off the ground). Starts at 0. Goes from -20 to 20.
- **Line color**: A color, starting at #9e8fff.
- **Line width**: Starts at 8 pixels. Goes from 0.5 to 100.

## Wires in

- [Lift a drawn path](https://github.com/GustafMos/rsmps/wiki/Path-wire) _(optional)_: A curve or route through space (drawn on the picture or a 3D path) that things can follow.
- [View from](https://github.com/GustafMos/rsmps/wiki/Camera-wire) _(optional)_: A 3D camera: the point of view, field of view and what it carries with it.
- [Size from](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Path](https://github.com/GustafMos/rsmps/wiki/Path-wire): A curve or route through space (drawn on the picture or a 3D path) that things can follow.
- [Preview](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Follow Path](https://github.com/GustafMos/rsmps/wiki/Follow-Path)
- [Path Camera](https://github.com/GustafMos/rsmps/wiki/Path-Camera)
- [Draw Path](https://github.com/GustafMos/rsmps/wiki/Draw-Path)

## See it working

These templates use it. Open one and press play.

- **Cube riding a loop** (template): A cube rides round a loop and turns to face where it is going. Change the shape on 3D Path (oval, figure eight, spiral...), or wire a path from Draw Path instead.
- **Fly-through camera** (template): A camera flies down a straight route past some 3D objects, looking ahead as it goes, and comes back. Change the route on 3D Path, or the objects in each 3D Object.
- **Frozen in space** (template): A cube glides across a 3D room filmed by a slowly moving camera and leaves cube statues standing in the room behind it. Press play, then swap the cube for your own video.
