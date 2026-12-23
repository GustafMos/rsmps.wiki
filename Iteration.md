Inside a Repeat group: the number of the current pass (0, 1, 2...), the same as a fraction 0..1, and the pass count. Wire it into any parameter to change it from pass to pass.

| | |
| --- | --- |
| Family | Math & Utility |
| Added in | [0.7.0](https://github.com/GustafMos/rsmps/releases/tag/v0.7.0) (2026-11-17) |
| Last updated | [0.7.0](https://github.com/GustafMos/rsmps/releases/tag/v0.7.0) (2026-11-17) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it. It needs no wires: it makes a number by itself.
2. Its outputs are Index, Fraction and Count: wire the ones you need into the nodes that use them.

## Settings

- **Pass**: Set it in the panel and watch what changes.

## Wires in

Nothing goes in: this node makes its result by itself.

## Wires out

- [Index](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Fraction](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Count](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [LFO](https://github.com/GustafMos/rsmps/wiki/LFO)
- [Batch Item](https://github.com/GustafMos/rsmps/wiki/Batch-Item)
