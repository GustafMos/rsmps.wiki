Which file of a batch is being processed: its number, how many there are, and its position from 0 to 1.

| | |
| --- | --- |
| Family | Math & Utility |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it. It needs no wires: it makes a number by itself.
2. Its outputs are Item number (0, 1, 2…), Total items and Position (0..1): wire the ones you need into the nodes that use them.

## Settings

This node has no settings. Wire it up and it does its job.

## Wires in

Nothing goes in: this node makes its result by itself.

## Wires out

- [Item number (0, 1, 2…)](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Total items](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Position (0..1)](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Combine XYZ](https://github.com/GustafMos/rsmps/wiki/Combine-XYZ)
- [Iteration](https://github.com/GustafMos/rsmps/wiki/Iteration)
- [Motion Path](https://github.com/GustafMos/rsmps/wiki/Motion-Path)
