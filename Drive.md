Gives a 3D Object car handling: it speeds up with Gas, turns with Steer and can drift. It remembers where the car is while the game plays.

| | |
| --- | --- |
| Family | Game |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.90.0-beta.25](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.25) (2026-12-15) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a Gamepad's Steer and Gas into this node.
2. Wire this node's Motion into your car's 3D Object (its Motion socket).
3. Open the Game page and press Play. Lower Grip for a drifty car, raise Top speed for a faster one.

## In more detail

Drives a car on the ground. Wire Steer and Gas from a Gamepad, wire Motion into your car's 3D Object, then press Play on the Game page. The car speeds up, slides in the corners and turns only while it moves.

## Settings

- **Steer**: Left is -1, right is 1. Wire a Gamepad's Steer here. Starts at 0. Goes from -1 to 1.
- **Gas**: Forward is 1, brake or reverse is -1. Wire a Gamepad's Gas here. Starts at 0. Goes from -1 to 1.
- **Top speed**: Fastest the car goes, in scene units per second. Starts at 14. Goes from 0.5 to 100.
- **Acceleration**: How quickly the car speeds up. Starts at 10. Goes from 0.5 to 100.
- **Turning**: Degrees per second at full steer and good speed. Starts at 120 degrees. Goes from 5 to 360.
- **Grip**: 1 keeps the car on rails. Lower slides and drifts in the corners. Starts at 0.8. Goes from 0 to 1.
- **Grass slows**: With a Track wired: how much driving on the grass slows the car. 0 = not at all, 1 = nearly stops. Starts at 0.6. Goes from 0 to 1.
- **Stop**: At 1 the car brakes to a halt and ignores Gas and Steer. Wire a Lap Counter's Finished here to stop it when the race is over. Starts at 0. Goes from 0 to 1.
- **Stop after laps**: With a Track wired: after this many laps the car brakes to a halt. 0 = never. (Older games use this. Better: wire a Lap Counter's Finished through a Previous Value node into Stop, so the number of laps is set in one place.) Starts at 0. Goes from 0 to 99, whole numbers only.
- **Start left-right**: Starts at 0. Goes from -1000 to 1000.
- **Start forward**: Away from the camera is positive. Starts at 0. Goes from -1000 to 1000.
- **Start direction**: 0 drives away from the camera. Positive turns right. Starts at 0 degrees. Goes from -360 to 360.
- **Braking**: How hard the brake slows the car. Starts at 25. Goes from 0.5 to 200.
- **Reverse speed**: Starts at 5. Goes from 0 to 50.
- **Height**: Up is positive. 0 puts a default 3D Object on the default floor (which is at -1). For a car scaled to 0.5, use -0.5. Starts at 0. Goes from -50 to 50.
- **Start on line**: With a Track wired and the Start settings left at 0: the car starts on the start line, facing along the road. A switch, on to start with.
- **Advanced outputs**: Shows Speed, Position and Chase angle on the node. A switch, off to start with.

## Wires in

- [Track](https://github.com/GustafMos/rsmps/wiki/Race-road-wire) _(optional)_: A closed race road (its center line and width).

## Wires out

- [Motion](https://github.com/GustafMos/rsmps/wiki/Motion-wire): Where a 3D object is and how it is turned (position, rotation, size).
- [Speed](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Position](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Chase angle](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Gamepad](https://github.com/GustafMos/rsmps/wiki/Gamepad)
- [3D Object](https://github.com/GustafMos/rsmps/wiki/3D-Object)

## See it working

These templates use it. Open one and press play.

- **Trippy Kart** (template): A neon kart race: drive the twisty road, grab the rainbow gems and finish 3 laps.
