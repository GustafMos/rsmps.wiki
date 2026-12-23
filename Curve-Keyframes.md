Animate a curve (the Master or a color curve of Curves) through a list of curves over the loop, each blended into the next.

| | |
| --- | --- |
| Family | Math & Utility |
| Added in | [0.90.0-beta.45](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.45) (2026-12-22) |
| Last updated | [0.90.0-beta.45](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.45) (2026-12-22) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire the Curve output into Master (or another curve) of a Curves node. It already moves: a straight line into more contrast and back.
2. Tap the picture of a key in the panel to change its curve. The Key button beside a curve setting makes this node and adds keys for you.
3. Choose how one key turns into the next under Blend.

## Settings

- **Curve keys**: Set it in the panel and watch what changes.
- **Blend**: How one key turns into the next: eased, at an even speed, or a jump at the next key. Choices: Smooth; Linear; Hold. Starts as Smooth.
- **Repeats**: Starts at 1 cycles per loop, or per second (the unit button). Goes from 1 to 256, whole numbers only.
- **At the end**: When looping, the last curve blends back into the first. Choices: Follow project; Always loop; Never. Starts as Follow project.
- **Hue curves**: A switch, off to start with.

## Wires in

- [Position (0..1)](https://github.com/GustafMos/rsmps/wiki/Number-wire) _(optional)_: A single number.

## Wires out

- [Curve](https://github.com/GustafMos/rsmps/wiki/Curve-wire): A curve (the shape a Curves setting uses); Curve Keyframes makes one that changes over the loop.

## Connect next

- [Curves](https://github.com/GustafMos/rsmps/wiki/Curves)
- [Keyframes](https://github.com/GustafMos/rsmps/wiki/Keyframes)
- [Color Keyframes](https://github.com/GustafMos/rsmps/wiki/Color-Keyframes)
