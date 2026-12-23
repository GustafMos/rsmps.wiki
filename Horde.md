Makes the swarm: it spawns just outside the screen, chases your hero, and grows wave after wave.

| | |
| --- | --- |
| Family | Game |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.90.0-beta.25](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.25) (2026-12-15) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire the Walker's Position into Chase this.
2. Wire Enemies into an Auto Attack and a Draw Arena. Wire Touching into a Health's Damage.
3. Wire the Auto Attack's Hits through a Previous Value (Crowd) into Hits, so your weapon can hurt them.

## Needs to be wired

- **Chase this** _(needed)_: Wire the Walker's Position: who they chase.

## In more detail

A swarm of enemies that walks at your hero from every side, more every wave. They get hurt by the Hits you wire in, and when one falls it shows up in Fallen so a Gem Drops can leave a gem. Tougher kinds join in later waves.

## Settings

- **Start with**: How many enemies are there at the start. Starts at 16. Goes from 1 to 100, whole numbers only.
- **More each wave**: How many more enemies each new wave brings (a little more as waves go on). Starts at 8. Goes from 0 to 50.
- **Seconds per wave**: How long a wave lasts. Starts at 14 seconds. Goes from 3 to 120.
- **Enemy speed**: How fast the usual enemy walks, in steps per second. Your hero walks at 6. Starts at 2.6. Goes from 0.5 to 8.
- **Toughness**: How much it takes to bring one down. 2 means twice as much. Starts at 1. Goes from 0.2 to 10.
- **Seed**: Another number, another swarm. Starts at 1. Goes from 0 to 9999, whole numbers only.
- **Most at once**: No more than this many enemies at one time (keeps the game fast). Starts at 300. Goes from 20 to 300, whole numbers only.
- **Come in from**: How far from the hero they appear, in steps. Past the edge of the screen. Starts at 17. Goes from 8 to 40.

## Wires in

- [Chase this](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire) _(optional)_: Three numbers (x, y, z), such as a position or a direction in 3D.
- [Hits](https://github.com/GustafMos/rsmps/wiki/Crowd-wire) _(optional)_: A crowd of moving things, such as enemies (their places and health).
- [Freeze](https://github.com/GustafMos/rsmps/wiki/Number-wire) _(optional)_: A single number.

## Wires out

- [Enemies](https://github.com/GustafMos/rsmps/wiki/Crowd-wire): A crowd of moving things, such as enemies (their places and health).
- [Touching](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Fallen](https://github.com/GustafMos/rsmps/wiki/Crowd-wire): A crowd of moving things, such as enemies (their places and health).
- [Defeated](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Wave](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Arena Walker](https://github.com/GustafMos/rsmps/wiki/Arena-Walker)
- [Auto Attack](https://github.com/GustafMos/rsmps/wiki/Auto-Attack)
- [Health](https://github.com/GustafMos/rsmps/wiki/Health)
- [Gem Drops](https://github.com/GustafMos/rsmps/wiki/Gem-Drops)
- [Draw Arena](https://github.com/GustafMos/rsmps/wiki/Draw-Arena)
- [Previous Value](https://github.com/GustafMos/rsmps/wiki/Previous-Value)

## See it working

These templates use it. Open one and press play.

- **Swarm Night** (template): Survive the swarm: walk a dark glowing field while waves of enemies close in, your weapon fires by itself, and gems you collect make you stronger.
