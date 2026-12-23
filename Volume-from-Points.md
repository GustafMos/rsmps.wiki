Makes a soft cloud of smoke out of points. Add it with points wired in and a picture of the cloud shows at once.

| | |
| --- | --- |
| Family | Points |
| Added in | [0.90.0-beta.12](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.12) (2026-12-12) |
| Last updated | [0.90.0-beta.18](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.18) (2026-12-14) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire points into Points (for example from To Points, or points you moved with Noise Move). The picture shows the cloud.
2. Thickness is how solid the cloud looks (low is thin mist, high is thick smoke). Softness is how big and wispy each puff is.
3. To use it among 3D things: wire the 3D Model output into a 3D Scene. The scene's camera and light then show it, and objects in front hide it.
4. The color comes from the points' Color values (one average color for the whole cloud). Points of size 0 make no fog.

## Needs to be wired

- **Points** _(needed)_: Wire points in, for example from To Points.

## In more detail

Turns a cloud of points into a cloud of smoke or fog. Wire the 3D Model output into a 3D Scene and the cloud is lit and hidden by other things in the scene like any fog. The color comes from the points.

## Settings

- **Thickness**: How solid the cloud looks. 0 is no fog, 1 is a soft cloud you can see into, higher is thick smoke. Starts at 1. Goes from 0 to 4.
- **Softness**: How big and wispy each puff is. Low keeps the shape of the points, high melts them into one soft cloud. Starts at 0.5. Goes from 0 to 1.
- **Wisps** _(advanced)_: How much fine wispy texture the cloud has. 0 is perfectly smooth. Starts at 0.35. Goes from 0 to 1.

## Wires in

- [Points](https://github.com/GustafMos/rsmps/wiki/Points-wire) _(needed)_: A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.
- [Camera](https://github.com/GustafMos/rsmps/wiki/Camera-wire) _(optional)_: A 3D camera: the point of view, field of view and what it carries with it.

## Wires out

- [3D Model](https://github.com/GustafMos/rsmps/wiki/3D-model-wire): A real 3D model made of meshes.
- [Picture](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Points](https://github.com/GustafMos/rsmps/wiki/Points-wire): A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.

## Connect next

- [To Points](https://github.com/GustafMos/rsmps/wiki/To-Points)
- [Fog](https://github.com/GustafMos/rsmps/wiki/Fog)
- [Smoke & Fire 3D](https://github.com/GustafMos/rsmps/wiki/Smoke-and-Fire-3D)
- [3D Scene](https://github.com/GustafMos/rsmps/wiki/3D-Scene)
