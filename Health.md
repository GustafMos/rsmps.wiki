Keeps your hero's health and says when the game is over.

| | |
| --- | --- |
| Family | Game |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.90.0-beta.25](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.25) (2026-12-15) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire the Horde's Touching into Damage.
2. Wire Left (0..1) into a Draw Arena's Health to show a bar under the hero.
3. Wire Dead through a Previous Value into the Walker's Slow down and the Horde's Freeze, and show a "Game over" text with it.

## Needs to be wired

- **Damage** _(needed)_: Wire the Horde's Touching: the more enemies touch, the faster it drains.

## In more detail

Your hero's health. It drains while enemies touch you and the game is over when it is empty. Wire the Horde's Touching into Damage. Dead turns to 1 at the end: send it through a Previous Value to freeze the hero and the swarm.

## Settings

- **Most health**: How much health you start with. Starts at 100. Goes from 1 to 1000.
- **Hurt per second**: Health lost every second for each enemy touching you. Starts at 6. Goes from 0.1 to 200.

## Wires in

- [Damage](https://github.com/GustafMos/rsmps/wiki/Number-wire) _(optional)_: A single number.
- [Heal](https://github.com/GustafMos/rsmps/wiki/Number-wire) _(optional)_: A single number.

## Wires out

- [Health](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Left (0..1)](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Dead](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Horde](https://github.com/GustafMos/rsmps/wiki/Horde)
- [Arena Walker](https://github.com/GustafMos/rsmps/wiki/Arena-Walker)
- [Game Timer](https://github.com/GustafMos/rsmps/wiki/Game-Timer)
- [Previous Value](https://github.com/GustafMos/rsmps/wiki/Previous-Value)

## See it working

These templates use it. Open one and press play.

- **Swarm Night** (template): Survive the swarm: walk a dark glowing field while waves of enemies close in, your weapon fires by itself, and gems you collect make you stronger.
