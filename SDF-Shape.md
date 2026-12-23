One solid shape for an SDF Scene: sphere, box, rounded box, torus, capsule, cylinder, cone, plane, octahedron or an extruded picture. Move, turn, size and colour it on its own.

| | |
| --- | --- |
| Family | SDF Modelling |
| Added in | [0.47.0](https://github.com/GustafMos/rsmps/releases/tag/v0.47.0) (2026-11-27) |
| Last updated | [0.52.0](https://github.com/GustafMos/rsmps/releases/tag/v0.52.0) (2026-11-27) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. It already works on its own. To feed it, wire a picture into Picture.
2. Change Shape, Radius and Width in the panel until it does what you want. Radius: Sphere, ring of the torus, capsule, cylinder, cone and octahedron.
3. Use the Shape output: wire it into a node that takes a 3D shape.

## In more detail

One solid shape for an SDF Scene: sphere, box, rounded box, torus, capsule, cylinder, cone, plane, octahedron or an extruded picture. Move, turn, size and colour it on its own. Combine shapes with SDF Boolean.

## Settings

- **Shape**: Choices: Sphere; Box; Rounded box; Torus; Capsule; Cylinder; Cone; Plane; Octahedron; Extruded picture. Starts as Sphere.
- **Radius**: Sphere, ring of the torus, capsule, cylinder, cone and octahedron. Starts at 0.5. Goes from 0.01 to 10.
- **Width**: Box width. For a picture: its longer side. Starts at 1. Goes from 0.01 to 20.
- **Height**: Starts at 1. Goes from 0.01 to 20.
- **Depth**: Box depth. For a picture: how thick it is extruded. Starts at 1. Goes from 0.01 to 20.
- **Tube radius**: Starts at 0.15. Goes from 0.01 to 5.
- **Move X**: Scene units. Wire a number here to move the shape. Starts at 0. Goes from -20 to 20.
- **Move Y**: Up is positive. Starts at 0. Goes from -20 to 20.
- **Move Z**: Away from the camera is positive. Starts at 0. Goes from -20 to 20.
- **Rotate X**: Starts at 0 degrees. Goes from -360 to 360.
- **Rotate Y**: Starts at 0 degrees. Goes from -360 to 360.
- **Rotate Z**: Starts at 0 degrees. Goes from -360 to 360.
- **Scale**: Makes the whole shape bigger or smaller about its own position. Starts at 1. Goes from 0.01 to 20.
- **Color**: A color, starting at #ccccd9.

## Wires in

- [Picture](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Shape](https://github.com/GustafMos/rsmps/wiki/3D-shape-SDF-wire): A solid 3D shape made from math (it can be combined and carved).

## Connect next

- [SDF Scene](https://github.com/GustafMos/rsmps/wiki/SDF-Scene)
- [SDF Modify](https://github.com/GustafMos/rsmps/wiki/SDF-Modify)
- [SDF Transform](https://github.com/GustafMos/rsmps/wiki/SDF-Transform)
