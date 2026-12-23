Puts all the points you wire in into one set, so you can move, color or draw them together.

| | |
| --- | --- |
| Family | Points |
| Added in | [0.90.0-beta.4](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.4) (2026-12-10) |
| Last updated | [0.90.0-beta.45](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.45) (2026-12-22) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a set of points into Points.
2. Wire more sets in. The order of the wires is the order of the points.
3. Points that lack a color or value get a plain default, so nothing is lost.
4. Wire the result into any points node, such as Draw Points.

## In more detail

Joins several sets of points into one, in the order you wire them. Every color and value is kept.

## Settings

This node has no settings. Wire it up and it does its job.

## Wires in

- [Points](https://github.com/GustafMos/rsmps/wiki/Points-wire) _(optional)_: A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points. Takes several wires.

## Wires out

- [Points](https://github.com/GustafMos/rsmps/wiki/Points-wire): A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.

## Connect next

- [Delete by Rule](https://github.com/GustafMos/rsmps/wiki/Delete-by-Rule)
- [Jitter](https://github.com/GustafMos/rsmps/wiki/Jitter)

## See it working

These templates use it. Open one and press play.

- **Sand and water** (template): A cube of sand and a ball of water fall onto each other. Change what each is made of on Set Material.
