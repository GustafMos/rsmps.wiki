Animate a color through a list of color stops over the loop, blended smoothly in perceptual (OKLab) space. An optional curve controls the pace.

| | |
| --- | --- |
| Family | Math & Utility |
| Added in | [0.5.0](https://github.com/GustafMos/rsmps/releases/tag/v0.5.0) (2026-11-16) |
| Last updated | [0.5.0](https://github.com/GustafMos/rsmps/releases/tag/v0.5.0) (2026-11-16) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. It already works on its own. To feed it, wire a number into Position (0..1).
2. Change Color stops, Pace and Repeats per loop in the panel until it does what you want. Pace: Position along the stops (0 = first color, 1 = last) over the loop. A straight line = even speed.
3. Use the Color output: wire it into a node that takes a color.

## Settings

- **Color stops**: A list of colors (3 to start with).
- **Pace**: Position along the stops (0 = first color, 1 = last) over the loop. A straight line = even speed. A curve you draw over the length of the loop.
- **Repeats**: Starts at 1 cycles per loop, or per second (the unit button). Goes from 1 to 256, whole numbers only.
- **At the end**: When looping, the last color fades back into the first. Choices: Follow project; Always loop; Never. Starts as Follow project.

## Wires in

- [Position (0..1)](https://github.com/GustafMos/rsmps/wiki/Number-wire) _(optional)_: A single number.

## Wires out

- [Color](https://github.com/GustafMos/rsmps/wiki/Color-wire): One color.

## Connect next

- [Keyframes](https://github.com/GustafMos/rsmps/wiki/Keyframes)
- [Color Mix](https://github.com/GustafMos/rsmps/wiki/Color-Mix)
- [LFO](https://github.com/GustafMos/rsmps/wiki/LFO)
