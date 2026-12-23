The number (or the vector) as it was a moment ago. Wire the same number through several delays to make things follow the leader.

| | |
| --- | --- |
| Family | Math & Utility |
| Added in | [0.5.0](https://github.com/GustafMos/rsmps/releases/tag/v0.5.0) (2026-11-16) |
| Last updated | [0.90.0-beta.45](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.45) (2026-12-22) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. It already works on its own. To feed it, wire a number into Number.
2. Change Delay, Delay in and Loop with project in the panel until it does what you want. Loop with project: In a looping project the start borrows from the end. Turn off for live signals.
3. Its outputs are Number and Vector: wire the ones you need into the nodes that use them.

## Settings

- **Delay**: Starts at 0.25. Goes from 0 to 36000.
- **Delay in**: Choices: Seconds; Frames. Starts as Seconds.
- **Loop with project**: In a looping project the start borrows from the end. Turn off for live signals. A switch, on to start with.
- **Live delay** _(advanced)_: On a live source: By pictures counts drawn pictures, so the delay grows when the computer is slow. By the clock keeps the delay the same in seconds and gets choppier instead. Choices: By pictures; By the clock. Starts as By pictures.

## Wires in

- [Number](https://github.com/GustafMos/rsmps/wiki/Number-wire) _(optional)_: A single number.
- [Vector](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire) _(optional)_: Three numbers (x, y, z), such as a position or a direction in 3D.

## Wires out

- [Number](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Vector](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.

## Connect next

- [Random](https://github.com/GustafMos/rsmps/wiki/Random)
- [Smooth](https://github.com/GustafMos/rsmps/wiki/Smooth)
- [Value](https://github.com/GustafMos/rsmps/wiki/Value)
