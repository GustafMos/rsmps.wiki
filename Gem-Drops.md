Drops gems from fallen enemies and lets your hero pick them up by walking near.

| | |
| --- | --- |
| Family | Game |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.90.0-beta.25](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.25) (2026-12-15) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire the Horde's Fallen into Fallen and the Walker's Position into Hero.
2. Wire Gems into a Draw Arena so you can see them.
3. Wire Collected into a Score Text, or into an Auto Attack's Power-up to get stronger.

## Needs to be wired

- **Fallen** _(needed)_: Wire the Horde's Fallen.
- **Hero** _(needed)_: Wire the Walker's Position: who picks them up.

## In more detail

Leaves a glowing gem where each enemy falls. Walk close and the gems fly to you. Gems counts how many you have collected: show it on screen or wire it into an Auto Attack's Power-up to get stronger.

## Settings

- **Pull in from**: How close you need to be for gems to fly to you, in steps. Starts at 4.5. Goes from 0.5 to 20.
- **Most on the ground**: More than this and the oldest fade away. Starts at 150. Goes from 10 to 300, whole numbers only.

## Wires in

- [Fallen](https://github.com/GustafMos/rsmps/wiki/Crowd-wire) _(optional)_: A crowd of moving things, such as enemies (their places and health).
- [Hero](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire) _(optional)_: Three numbers (x, y, z), such as a position or a direction in 3D.

## Wires out

- [Gems](https://github.com/GustafMos/rsmps/wiki/Crowd-wire): A crowd of moving things, such as enemies (their places and health).
- [Collected](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Horde](https://github.com/GustafMos/rsmps/wiki/Horde)
- [Arena Walker](https://github.com/GustafMos/rsmps/wiki/Arena-Walker)
- [Auto Attack](https://github.com/GustafMos/rsmps/wiki/Auto-Attack)
- [Draw Arena](https://github.com/GustafMos/rsmps/wiki/Draw-Arena)

## See it working

These templates use it. Open one and press play.

- **Swarm Night** (template): Survive the swarm: walk a dark glowing field while waves of enemies close in, your weapon fires by itself, and gems you collect make you stronger.
