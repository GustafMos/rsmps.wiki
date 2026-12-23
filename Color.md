Holds one color. Use it as a color setting, or as a flat picture the size of the frame.

| | |
| --- | --- |
| Family | Generate |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.80.0-beta.3](https://github.com/GustafMos/rsmps/releases/tag/v0.80.0-beta.3) (2026-12-08) |
| Used in | 3 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Pick the color with the swatch.
2. To use it as a background, drag from its Color dot onto any picture input (for example Blend or Merge). To match another picture's size, wire that picture into Size from and use the new Picture dot.
3. To use it as a color setting, drag from its Color dot onto a color setting of another node, such as Fill color on Shape.
4. Several nodes can share one Color: change it here and they all follow.

## In more detail

One color. Plug it into any color setting, or into a picture input to fill the frame with it.

## Settings

- **Color**: A color, starting at #ffffff.

## Wires in

- [Size from](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Color](https://github.com/GustafMos/rsmps/wiki/Color-wire): One color.
- [Picture](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Gradient](https://github.com/GustafMos/rsmps/wiki/Gradient)
- [Shape](https://github.com/GustafMos/rsmps/wiki/Shape)

## See it working

These templates use it. Open one and press play.

- **Feedback tunnel** (template): A spinning star fed back into itself: a color-shifting tunnel with a glow.
- **Pixel Reveal** (template): Your picture appears as a staircase of blocks, half-dissolved into checks and dots, over a dark background. Plays by itself.
- **Scope Waterfall** (template): A glowing sound line with its past stacked behind it, like a ridge-line album cover. Swap the Oscillator for your sound.
