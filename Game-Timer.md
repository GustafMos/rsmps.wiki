Counts how long you have been playing.

| | |
| --- | --- |
| Family | Game |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.90.0-beta.25](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.25) (2026-12-15) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire its Seconds into a Score Text.
2. Wire a Health's Dead (through a Previous Value) into Stop so it freezes when the game is over.

## In more detail

Counts the seconds since the game started. It stops counting while Stop is above 0 (wire a Health's Dead through Previous Value), so it shows how long you lasted.

## Settings

This node has no settings. Wire it up and it does its job.

## Wires in

- [Stop](https://github.com/GustafMos/rsmps/wiki/Number-wire) _(optional)_: A single number.

## Wires out

- [Seconds](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Health](https://github.com/GustafMos/rsmps/wiki/Health)
- [Score Text](https://github.com/GustafMos/rsmps/wiki/Score-Text)

## See it working

These templates use it. Open one and press play.

- **Swarm Night** (template): Survive the swarm: walk a dark glowing field while waves of enemies close in, your weapon fires by itself, and gems you collect make you stronger.
