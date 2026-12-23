Tells you which lap the car is on, how far round the track it is, and when the race is over.

| | |
| --- | --- |
| Family | Game |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.90.0-beta.25](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.25) (2026-12-15) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a Race Track's Track and a Drive's Motion into this node.
2. Set how many Laps the race has.
3. Open the Game page and press Play. Lap, Progress and Finished are numbers you can wire into other nodes.

## In more detail

Counts the laps of your car on a Race Track. Wire the Track from the Race Track and the Motion from Drive, then press Play on the Game page. It only counts laps driven the right way round: reversing over the start line does not count.

## Settings

- **Laps**: How many laps the race has. Starts at 3. Goes from 1 to 99, whole numbers only.
- **Advanced outputs**: Shows Lap time and Best lap on the node. A switch, off to start with.

## Wires in

- [Track](https://github.com/GustafMos/rsmps/wiki/Race-road-wire) _(optional)_: A closed race road (its center line and width).
- [Motion](https://github.com/GustafMos/rsmps/wiki/Motion-wire) _(optional)_: Where a 3D object is and how it is turned (position, rotation, size).

## Wires out

- [Lap](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Progress](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Finished](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Lap time](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Best lap](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Race Track](https://github.com/GustafMos/rsmps/wiki/Race-Track)
- [Drive](https://github.com/GustafMos/rsmps/wiki/Drive)

## See it working

These templates use it. Open one and press play.

- **Trippy Kart** (template): A neon kart race: drive the twisty road, grab the rainbow gems and finish 3 laps.
