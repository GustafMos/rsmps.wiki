Hollows a 3D shape out into a thin skin.

| | |
| --- | --- |
| Family | Generate |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a Solid into this node: the Solid output of a 3D Object or 3D Boolean.
2. Set the Wall thickness: small is a thin eggshell, large is nearly solid.
3. Cut a piece out with a 3D Boolean afterwards to see inside.
4. The result is drawn right here. Wire its Solid output on into more 3D tools or a 3D Boolean.

## Needs to be wired

- **Solid** _(needed)_: Wire a Solid here: the Solid output of a 3D Object or 3D Boolean.

## In more detail

Hollows a 3D shape out into a thin skin, like an eggshell. Wire the Solid of a 3D Object or 3D Boolean into it.

## Settings

- **Wall thickness**: How thick the skin is. Starts at 0.08. Goes from 0.001 to 2.

## Wires in

- [Solid](https://github.com/GustafMos/rsmps/wiki/3D-shape-SDF-wire) _(needed)_: A solid 3D shape made from math (it can be combined and carved).
- [Camera](https://github.com/GustafMos/rsmps/wiki/Camera-wire) _(optional)_: A 3D camera: the point of view, field of view and what it carries with it.
- [Material](https://github.com/GustafMos/rsmps/wiki/Material-wire) _(optional)_: What the surface of a 3D object looks like (color, shine, texture).
- [Size from](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Solid](https://github.com/GustafMos/rsmps/wiki/3D-shape-SDF-wire): A solid 3D shape made from math (it can be combined and carved).
- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [3D Object](https://github.com/GustafMos/rsmps/wiki/3D-Object)
- [3D Boolean](https://github.com/GustafMos/rsmps/wiki/3D-Boolean)
- [Bevel 3D](https://github.com/GustafMos/rsmps/wiki/Bevel-3D)
