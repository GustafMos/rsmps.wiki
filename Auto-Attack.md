Hurts the enemies near your hero, all the time, with no button.

| | |
| --- | --- |
| Family | Game |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.90.0-beta.25](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.25) (2026-12-15) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire the Walker's Position into From and the Horde's Enemies into Enemies.
2. Wire Hits through a Previous Value (set to Crowd) into the Horde's Hits. Wire Shots into a Draw Arena's Weapon.
3. Pick a Weapon style. Wire a Gem Drops' Gems into Power-up to get stronger as you collect.

## Needs to be wired

- **From** _(needed)_: Wire the Walker's Position: where it attacks from.
- **Enemies** _(needed)_: Wire the Horde's Enemies: who it attacks.

## In more detail

Your weapon. It attacks by itself, nothing to press. Pick blades that spin around you, shots at the nearest enemies, or a ring that pulses outward. Collecting gems makes it stronger when you wire Gems into Power-up.

## Settings

- **Weapon style**: Choices: Spinning blades; Shots at enemies; Pulse ring. Starts as Spinning blades.
- **Damage**: How hard each hit is. A usual enemy has 10. Starts at 7. Goes from 1 to 100.
- **Speed**: Hits per second (blades), shots per second, or pulses per second. Starts at 2.5. Goes from 0.2 to 12.
- **Reach**: How far it reaches, in steps. Blades stay close, shots go further. Starts at 6. Goes from 2 to 20.
- **How many**: Blades around you, or enemies hit by each volley. Not used by the pulse ring. Starts at 3. Goes from 1 to 8, whole numbers only.

## Wires in

- [From](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire) _(optional)_: Three numbers (x, y, z), such as a position or a direction in 3D.
- [Enemies](https://github.com/GustafMos/rsmps/wiki/Crowd-wire) _(optional)_: A crowd of moving things, such as enemies (their places and health).
- [Power-up](https://github.com/GustafMos/rsmps/wiki/Number-wire) _(optional)_: A single number.

## Wires out

- [Hits](https://github.com/GustafMos/rsmps/wiki/Crowd-wire): A crowd of moving things, such as enemies (their places and health).
- [Shots](https://github.com/GustafMos/rsmps/wiki/Crowd-wire): A crowd of moving things, such as enemies (their places and health).

## Connect next

- [Horde](https://github.com/GustafMos/rsmps/wiki/Horde)
- [Arena Walker](https://github.com/GustafMos/rsmps/wiki/Arena-Walker)
- [Draw Arena](https://github.com/GustafMos/rsmps/wiki/Draw-Arena)
- [Gem Drops](https://github.com/GustafMos/rsmps/wiki/Gem-Drops)
- [Previous Value](https://github.com/GustafMos/rsmps/wiki/Previous-Value)

## See it working

These templates use it. Open one and press play.

- **Swarm Night** (template): Survive the swarm: walk a dark glowing field while waves of enemies close in, your weapon fires by itself, and gems you collect make you stronger.
