A place to model with SDF shapes. It starts with one sphere; double-click it to open it and add more shapes, combine them smoothly, mirror or repeat them.

| | |
| --- | --- |
| Family | SDF Modelling |
| Added in | [0.47.0](https://github.com/GustafMos/rsmps/releases/tag/v0.47.0) (2026-11-27) |
| Last updated | [0.47.0](https://github.com/GustafMos/rsmps/releases/tag/v0.47.0) (2026-11-27) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. It already works on its own. To feed it, wire a camera into Camera.
2. Its outputs are Image, Depth and Scene: wire the ones you need into the nodes that use them.

## In more detail

A place to model with SDF shapes. It starts with one sphere; double-click it to open it and add more shapes, combine them smoothly, mirror or repeat them. It draws the result, and can also be wired into another SDF Scene.

## Settings

This node has no settings. Wire it up and it does its job.

## Wires in

- [Camera](https://github.com/GustafMos/rsmps/wiki/Camera-wire) _(optional)_: A 3D camera: the point of view, field of view and what it carries with it.
- [Material](https://github.com/GustafMos/rsmps/wiki/Material-wire) _(optional)_: What the surface of a 3D object looks like (color, shine, texture).
- [Size from](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Depth](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Scene](https://github.com/GustafMos/rsmps/wiki/3D-shape-SDF-wire): A solid 3D shape made from math (it can be combined and carved).

## Connect next

- [SDF Shape](https://github.com/GustafMos/rsmps/wiki/SDF-Shape)
- [SDF Modify](https://github.com/GustafMos/rsmps/wiki/SDF-Modify)
- [SDF Render](https://github.com/GustafMos/rsmps/wiki/SDF-Render)
