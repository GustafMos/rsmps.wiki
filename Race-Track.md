Makes a racing road (oval, kidney, figure eight, twisty or random) and draws it on the floor. It also hands the road to Drive and Lap Counter.

| | |
| --- | --- |
| Family | Game |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.90.0-beta.25](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.25) (2026-12-15) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Pick a Shape. For a surprise, choose Random and change the Seed.
2. Wire its Track into Drive (the car slows on the grass and stays near the road) and into a Lap Counter.
3. To see the road from your game camera, wire its Track into a Draw Track node, give that the same 3D Camera as your car, and merge its Image between your floor and your car.

## In more detail

A closed racing road with colorful curbs and a checkered start line, drawn on the floor. On its own it shows the track from above. Wire its Track into Drive and Lap Counter so the car stays on the road and laps are counted, and into a Draw Track node to see it from your game camera.

## Settings

- **Shape**: Choices: Oval; Kidney; Figure eight; Twisty; Random. Starts as Oval.
- **Seed**: Another number, another road. Starts at 1. Goes from 0 to 9999, whole numbers only.
- **Size**: About half the width of the whole track, in scene units. Starts at 18. Goes from 4 to 80.
- **Road width**: Starts at 3.4. Goes from 0.6 to 12.
- **Road**: A color, starting at #210d4d.
- **Edge stripe 1**: A color, starting at #ff1f99.
- **Edge stripe 2**: A color, starting at #1affe6.
- **Start line**: A checkered line across the road where the lap starts. A switch, on to start with.
- **Line color**: The dashes down the middle and the light squares of the start line. A color, starting at #fff28c.

## Wires in

- [Camera](https://github.com/GustafMos/rsmps/wiki/Camera-wire) _(optional)_: A 3D camera: the point of view, field of view and what it carries with it.

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Track](https://github.com/GustafMos/rsmps/wiki/Race-road-wire): A closed race road (its center line and width).

## Connect next

- [Draw Track](https://github.com/GustafMos/rsmps/wiki/Draw-Track)
- [Drive](https://github.com/GustafMos/rsmps/wiki/Drive)
- [Lap Counter](https://github.com/GustafMos/rsmps/wiki/Lap-Counter)

## See it working

These templates use it. Open one and press play.

- **Trippy Kart** (template): A neon kart race: drive the twisty road, grab the rainbow gems and finish 3 laps.
