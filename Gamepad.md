Turns the keys, gamepad or on-screen stick into numbers you can wire into anything: steering, speed, jumping.

| | |
| --- | --- |
| Family | Game |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.90.0-beta.25](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.25) (2026-12-15) |
| Used in | 4 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire Steer and Gas into a Drive node (or any number setting).
2. Open the Game page and press Play.
3. Use the arrow keys or W A S D, a gamepad, or the on-screen stick on a phone. Turn on Advanced outputs for a free stick and three buttons.

## In more detail

What the player presses, as numbers. Arrow keys or W A S D steer and speed up, a gamepad works too, and on a phone an on-screen stick and buttons appear while the game plays. All numbers are 0 when the game is not playing.

## Settings

- **Live tick**: Text.
- **Advanced outputs**: Shows the free Stick and the three buttons A, B and C. A switch, off to start with.

## Wires in

Nothing goes in: this node makes its result by itself.

## Wires out

- [Steer](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Gas](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Stick](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Button A](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Button B](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Button C](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Drive](https://github.com/GustafMos/rsmps/wiki/Drive)
- [Walk Controls](https://github.com/GustafMos/rsmps/wiki/Walk-Controls)

## See it working

These templates use it. Open one and press play.

- **Trippy Kart** (template): A neon kart race: drive the twisty road, grab the rainbow gems and finish 3 laps.
- **Burrow** (template): A dig-and-build side view: walk the hills, dig down into caves for glowing crystals, and build steps back up.
- **Swarm Night** (template): Survive the swarm: walk a dark glowing field while waves of enemies close in, your weapon fires by itself, and gems you collect make you stronger.
