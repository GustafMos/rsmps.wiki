Makes a chart for setting up a projector or a screen. The Alignment Grid shows whether the picture is cropped, stretched or crooked.

| | |
| --- | --- |
| Family | Generate |
| Added in | [0.90.0-beta.30](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.30) (2026-12-15) |
| Last updated | [0.90.0-beta.46](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.46) (2026-12-22) |
| Used in | 4 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. It already shows the Alignment Grid on its own. To match another picture's size, wire that picture into Size from.
2. Pick a Pattern: Alignment Grid for position and shape, Color Bars for color, Grey Ramp for brightness, Pixel Check for focus and scaling.
3. Wire it into Output (or Corner Pin first) and open the Output window on the projector.

## In more detail

A chart for setting up a projector or a screen: alignment grid, color bars, grey ramp, full white or a pixel check.

## Settings

- **Pattern**: Alignment Grid: lines from the centre, circle, diagonals and a 1 pixel outline at the very edge. Color Bars: 8 bars at full strength. Grey Ramp: smooth above, 16 steps below. Pixel Check: single-pixel checkerboard and lines, to judge focus and scaling. Choices: Alignment Grid; Color Bars; Grey Ramp; Full White; Pixel Check. Starts as Alignment Grid.
- **Cell**: Distance between grid lines, counted from the centre. Starts at 120 pixels. Goes from 8 to 1000.
- **Line**: Thickness of the grid lines. The centre cross is twice as thick. Starts at 2 pixels. Goes from 1 to 40.
- **Line Color**: Color of the grid lines. A color, starting at #ffffff.

## Wires in

- [Size from](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Corner Pin](https://github.com/GustafMos/rsmps/wiki/Corner-Pin)
- [Edge Blend](https://github.com/GustafMos/rsmps/wiki/Edge-Blend)
- [Pattern](https://github.com/GustafMos/rsmps/wiki/Pattern)

## See it working

These templates use it. Open one and press play.

- **Projection Mapping** (template): Line a picture up with a wall or an object. Open the Output window on the projector, then drag the four corners on the picture.
- **Replace a screen** (template): A picture sticks to a surface in a handheld clip. Swap the clip for your video, put the Planar Track corners on the screen and press Track.
- **Projection Map: three surfaces** (template): One projector, three things to light: the left, middle and right third of a picture, each placed on its own surface. Select the Projection Map and drag the corners onto your surfaces.
