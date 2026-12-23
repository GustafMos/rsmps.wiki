Shows a Race Track's road from your game camera.

| | |
| --- | --- |
| Family | Game |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.90.0-beta.25](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.25) (2026-12-15) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a Race Track's Track into this node.
2. Wire the same 3D Camera your car uses into this node.
3. Merge its Image between your floor and your car.

## In more detail

Draws a Race Track from a 3D Camera, on the floor, see-through where there is no road. Use it when the camera follows the car: the road cannot take that camera itself, because the car already waits for the road.

## Settings

This node has no settings. Wire it up and it does its job.

## Wires in

- [Track](https://github.com/GustafMos/rsmps/wiki/Race-road-wire) _(optional)_: A closed race road (its center line and width).
- [Camera](https://github.com/GustafMos/rsmps/wiki/Camera-wire) _(optional)_: A 3D camera: the point of view, field of view and what it carries with it.

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Race Track](https://github.com/GustafMos/rsmps/wiki/Race-Track)
- [3D Camera](https://github.com/GustafMos/rsmps/wiki/3D-Camera)

## See it working

These templates use it. Open one and press play.

- **Trippy Kart** (template): A neon kart race: drive the twisty road, grab the rainbow gems and finish 3 laps.
