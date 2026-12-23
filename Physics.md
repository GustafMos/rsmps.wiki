Makes objects fall and bounce. Wire the World AR Camera into this node and they land on the real floor.

| | |
| --- | --- |
| Family | Generate |
| Added in | [0.54.0](https://github.com/GustafMos/rsmps/releases/tag/v0.54.0) (2026-11-27) |
| Last updated | [0.90.0-beta.22](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.22) (2026-12-15) |
| Used in | 2 built-in templates and presets |

## Known limitations

- It cannot loop smoothly: it starts again at every loop.

## How to use

1. Select a 3D object or SDF shape and choose Falls under Physics in its settings. That adds this node and wires it for you.
2. In the AR view, wire the World AR Camera into the AR camera socket: the objects use the real floor and stand where you placed them.
3. Press play. It starts again from the start pose every loop. In the AR view it keeps falling in real time: Restart physics in the AR view drops everything again, and raising the object drops it from that height onto the real floor.
4. To drop things in water: tick them in the Water Surface settings (Things in the water), or choose Drop into water in the object's Physics settings. That wires the water into this node: objects then splash in, sink a little, pop up and float, rocking with the waves. The floor moves to the bottom of the water. To blow things away, select an Explosion 3D and tick them in its "Blows these away" list: its Blast is wired into Explosion here and they fly off when it goes off.

## In more detail

Makes objects fall, bounce and pile up on a floor, or splash into water and float on it (wire a Water Surface into Water). The easy way: select a 3D object or an SDF shape and choose Falls under Physics in its settings. Each object gets one wire from this node. It starts again from the start pose every loop and gives the same result every time you scrub or export. In the AR view it runs on in real time instead, from the moment you place the objects.

## Settings

- **Bodies**: Set it in the panel and watch what changes.
- **Gravity**: How strongly things fall, in scene units per second squared. 9.81 is Earth when one unit is a metre. Starts at 9.81. Goes from 0 to 100.
- **Gravity points**: Which way things fall. For any other way wire a vector into Gravity XYZ. Choices: Down; Up; Left; Right; Away from the camera; Toward the camera. Starts as Down.
- **Air drag**: Slows moving and spinning bodies, like air and rolling resistance. 0 lets a ball roll for ever. Starts at 0. Goes from 0 to 20.
- **Floor**: Automatic uses the floor of the connected camera (the AR camera knows where the real floor is), or -1 when there is none. Custom height uses the number below. Old fixed height is how projects from before Automatic worked: with an AR camera connected it uses the real floor instead. Off lets things fall for ever. Things fall toward the real down of the placed object. If the real floor moves by more than 1 mm, the fall starts over. Choices: Automatic; Custom height; Old fixed height; Off. Starts as Automatic.
- **Floor height**: Up is positive. The default -1 is the bottom of a default 3D Object (2 units tall) and the surface the World AR Camera stands objects on. Starts at -1. Goes from -50 to 50.
- **Floor bounce**: How much the floor and walls bounce things back. It is averaged with each body's own Bounciness. Starts at 0.3. Goes from 0 to 1.5.
- **Floor grip** _(advanced)_: Friction of the floor and walls. 0 is ice. Starts at 0.6. Goes from 0 to 5.
- **Walls**: Four walls around the floor so things stay in a box. A switch, off to start with.
- **Room width** _(advanced)_: Starts at 8. Goes from 0.5 to 100.
- **Room depth** _(advanced)_: Starts at 8. Goes from 0.5 to 100.
- **Speed**: 1 is real time. 0.25 is slow motion. Starts at 1. Goes from 0.05 to 4.
- **Substeps**: Smaller steps inside each frame: steadier stacks and fast bodies, a little slower. Starts at 1. Goes from 1 to 8, whole numbers only.
- **Start at**: When the simulation begins, in seconds. Before this the bodies wait at their start poses. Every loop starts again from there: the simulation cannot carry on across the loop point, because every frame has to look the same each time you play, scrub or export. Starts at 0 seconds. Goes from 0 to 600.
- **Push who**: 0 pushes every falling body, 1 to 16 only that body. Starts at 0. Goes from 0 to 16, whole numbers only.
- **Hit limit**: Hits only reports knocks that change a body's speed by more than this (units per second). Starts at 1.5. Goes from 0 to 50.
- **Extra body**: Which body Position of extra body and Rotation of extra body report. The outputs 1 to 8 are fixed. Starts at 9. Goes from 1 to 16, whole numbers only.
- **View turn**: Where the preview looks from (used when no Camera is wired). Starts at 25 degrees. Goes from -180 to 180.
- **View tilt**: Starts at 20 degrees. Goes from -80 to 80.
- **View distance**: Not used any more: the preview frames the bodies by itself. Starts at 9. Goes from 1 to 100.
- **Advanced inputs**: Shows the Gravity, Push and old Move / Turn sockets on the node. A switch, off to start with.
- **Advanced outputs**: Shows Preview, Moving, Hits and the plain Position / Rotation numbers on the node. A switch, off to start with.

## Wires in

- [Body 1 follows](https://github.com/GustafMos/rsmps/wiki/Motion-wire) _(optional)_: Where a 3D object is and how it is turned (position, rotation, size).
- [Body 2 follows](https://github.com/GustafMos/rsmps/wiki/Motion-wire) _(optional)_: Where a 3D object is and how it is turned (position, rotation, size).
- [Body 3 follows](https://github.com/GustafMos/rsmps/wiki/Motion-wire) _(optional)_: Where a 3D object is and how it is turned (position, rotation, size).
- [Body 4 follows](https://github.com/GustafMos/rsmps/wiki/Motion-wire) _(optional)_: Where a 3D object is and how it is turned (position, rotation, size).
- [Body 5 follows](https://github.com/GustafMos/rsmps/wiki/Motion-wire) _(optional)_: Where a 3D object is and how it is turned (position, rotation, size).
- [Body 6 follows](https://github.com/GustafMos/rsmps/wiki/Motion-wire) _(optional)_: Where a 3D object is and how it is turned (position, rotation, size).
- [Body 7 follows](https://github.com/GustafMos/rsmps/wiki/Motion-wire) _(optional)_: Where a 3D object is and how it is turned (position, rotation, size).
- [Body 8 follows](https://github.com/GustafMos/rsmps/wiki/Motion-wire) _(optional)_: Where a 3D object is and how it is turned (position, rotation, size).
- [Body 9 follows](https://github.com/GustafMos/rsmps/wiki/Motion-wire) _(optional)_: Where a 3D object is and how it is turned (position, rotation, size).
- [Body 10 follows](https://github.com/GustafMos/rsmps/wiki/Motion-wire) _(optional)_: Where a 3D object is and how it is turned (position, rotation, size).
- [Body 11 follows](https://github.com/GustafMos/rsmps/wiki/Motion-wire) _(optional)_: Where a 3D object is and how it is turned (position, rotation, size).
- [Body 12 follows](https://github.com/GustafMos/rsmps/wiki/Motion-wire) _(optional)_: Where a 3D object is and how it is turned (position, rotation, size).
- [Body 13 follows](https://github.com/GustafMos/rsmps/wiki/Motion-wire) _(optional)_: Where a 3D object is and how it is turned (position, rotation, size).
- [Body 14 follows](https://github.com/GustafMos/rsmps/wiki/Motion-wire) _(optional)_: Where a 3D object is and how it is turned (position, rotation, size).
- [Body 15 follows](https://github.com/GustafMos/rsmps/wiki/Motion-wire) _(optional)_: Where a 3D object is and how it is turned (position, rotation, size).
- [Body 16 follows](https://github.com/GustafMos/rsmps/wiki/Motion-wire) _(optional)_: Where a 3D object is and how it is turned (position, rotation, size).
- [Gravity XYZ](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire) _(optional)_: Three numbers (x, y, z), such as a position or a direction in 3D.
- [Push](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire) _(optional)_: Three numbers (x, y, z), such as a position or a direction in 3D.
- [Push now](https://github.com/GustafMos/rsmps/wiki/Number-wire) _(optional)_: A single number.
- [AR camera](https://github.com/GustafMos/rsmps/wiki/Camera-wire) _(optional)_: A 3D camera: the point of view, field of view and what it carries with it.
- [Water](https://github.com/GustafMos/rsmps/wiki/Water-wire) _(optional)_: A water surface: its level, waves and tint.
- [Explosion](https://github.com/GustafMos/rsmps/wiki/Blast-wire) _(optional)_: An explosion: where and when it goes off, how big and how hard it pushes.
- [Move body 1](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire) _(optional)_: Three numbers (x, y, z), such as a position or a direction in 3D.
- [Turn body 1](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire) _(optional)_: Three numbers (x, y, z), such as a position or a direction in 3D.
- [Move body 2](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire) _(optional)_: Three numbers (x, y, z), such as a position or a direction in 3D.
- [Turn body 2](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire) _(optional)_: Three numbers (x, y, z), such as a position or a direction in 3D.
- [Move body 3](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire) _(optional)_: Three numbers (x, y, z), such as a position or a direction in 3D.
- [Turn body 3](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire) _(optional)_: Three numbers (x, y, z), such as a position or a direction in 3D.
- [Move body 4](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire) _(optional)_: Three numbers (x, y, z), such as a position or a direction in 3D.
- [Turn body 4](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire) _(optional)_: Three numbers (x, y, z), such as a position or a direction in 3D.

## Wires out

- [Body 1](https://github.com/GustafMos/rsmps/wiki/Motion-wire): Where a 3D object is and how it is turned (position, rotation, size).
- [Body 2](https://github.com/GustafMos/rsmps/wiki/Motion-wire): Where a 3D object is and how it is turned (position, rotation, size).
- [Body 3](https://github.com/GustafMos/rsmps/wiki/Motion-wire): Where a 3D object is and how it is turned (position, rotation, size).
- [Body 4](https://github.com/GustafMos/rsmps/wiki/Motion-wire): Where a 3D object is and how it is turned (position, rotation, size).
- [Body 5](https://github.com/GustafMos/rsmps/wiki/Motion-wire): Where a 3D object is and how it is turned (position, rotation, size).
- [Body 6](https://github.com/GustafMos/rsmps/wiki/Motion-wire): Where a 3D object is and how it is turned (position, rotation, size).
- [Body 7](https://github.com/GustafMos/rsmps/wiki/Motion-wire): Where a 3D object is and how it is turned (position, rotation, size).
- [Body 8](https://github.com/GustafMos/rsmps/wiki/Motion-wire): Where a 3D object is and how it is turned (position, rotation, size).
- [Body 9](https://github.com/GustafMos/rsmps/wiki/Motion-wire): Where a 3D object is and how it is turned (position, rotation, size).
- [Body 10](https://github.com/GustafMos/rsmps/wiki/Motion-wire): Where a 3D object is and how it is turned (position, rotation, size).
- [Body 11](https://github.com/GustafMos/rsmps/wiki/Motion-wire): Where a 3D object is and how it is turned (position, rotation, size).
- [Body 12](https://github.com/GustafMos/rsmps/wiki/Motion-wire): Where a 3D object is and how it is turned (position, rotation, size).
- [Body 13](https://github.com/GustafMos/rsmps/wiki/Motion-wire): Where a 3D object is and how it is turned (position, rotation, size).
- [Body 14](https://github.com/GustafMos/rsmps/wiki/Motion-wire): Where a 3D object is and how it is turned (position, rotation, size).
- [Body 15](https://github.com/GustafMos/rsmps/wiki/Motion-wire): Where a 3D object is and how it is turned (position, rotation, size).
- [Body 16](https://github.com/GustafMos/rsmps/wiki/Motion-wire): Where a 3D object is and how it is turned (position, rotation, size).
- [Preview](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Moving](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Hits](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Position 1](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Rotation 1](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Position 2](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Rotation 2](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Position 3](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Rotation 3](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Position 4](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Rotation 4](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Position 5](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Rotation 5](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Position 6](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Rotation 6](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Position 7](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Rotation 7](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Position 8](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Rotation 8](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Position of extra body](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Rotation of extra body](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.

## Connect next

- [World AR Camera](https://github.com/GustafMos/rsmps/wiki/World-AR-Camera)
- [3D Object](https://github.com/GustafMos/rsmps/wiki/3D-Object)
- [Water Surface](https://github.com/GustafMos/rsmps/wiki/Water-Surface)
- [Explosion 3D](https://github.com/GustafMos/rsmps/wiki/Explosion-3D)

## See it working

These templates use it. Open one and press play.

- **Floating objects** (template): A lake with a ball that floats and a box that sinks. Both fall in with a splash. Press play. To add your own, select a 3D Object and press Put in water.
