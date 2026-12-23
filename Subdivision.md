Rounds off a 3D Model like a subdivision modifier: every face is split and the surface settles into a smooth shape. Sharp edges can stay crisp.

| | |
| --- | --- |
| Family | Generate |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.90.0-beta.52](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.52) (2026-12-22) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a 3D Model into this node (the 3D Model output of a 3D Object, 3D Modeler or a loaded file).
2. Raise Levels to round it more. Each level makes four times as many faces; Render levels can go higher for the final picture.
3. Lower Crease angle to keep more edges crisp, or set it to 180 to round everything.
4. Wire the 3D Model output on, for example into a 3D Scene.

## Needs to be wired

- **3D Model** _(needed)_: Wire a 3D Model in.

## In more detail

The subdivision surface modifier: makes a 3D Model round and dense, so low poly shapes look smooth, while edges over the Crease angle stay crisp. For 3D Models; for Solids use Bevel 3D. Stops at 1.5 million triangles.

## Settings

- **Levels**: How many times the faces are split while you work. Each level makes 4 times as many. Starts at 2. Goes from 0 to 4, whole numbers only.
- **Render levels**: Levels used for the exported picture or video. Same = as Levels. Choices: Same; 0; 1; 2; 3; 4; 5. Starts as Same.
- **Method**: Catmull-Clark is the usual choice and can keep edges crisp. Loop works on the triangles as they are. Choices: Catmull-Clark; Loop. Starts as Catmull-Clark.
- **Crease angle**: Edges sharper than this stay crisp. 180 rounds everything. Starts at 40 degrees. Goes from 0 to 180.
- **Crease sharpness**: How many levels the creased edges stay sharp for. Lower gives a softer, rounder rim. Starts at 5. Goes from 0 to 5.
- **Shading**: Smooth hides the facets; Flat shows each little face. Choices: Smooth; Flat. Starts as Smooth.

## Wires in

- [3D Model](https://github.com/GustafMos/rsmps/wiki/3D-model-wire) _(needed)_: A real 3D model made of meshes.

## Wires out

- [3D Model](https://github.com/GustafMos/rsmps/wiki/3D-model-wire): A real 3D model made of meshes.
- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [3D Modeler](https://github.com/GustafMos/rsmps/wiki/3D-Modeler)
- [Noise Deform 3D](https://github.com/GustafMos/rsmps/wiki/Noise-Deform-3D)
- [3D Object](https://github.com/GustafMos/rsmps/wiki/3D-Object)
- [3D Scene](https://github.com/GustafMos/rsmps/wiki/3D-Scene)
