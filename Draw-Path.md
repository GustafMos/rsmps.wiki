Draws a line through points you tap on the picture. The line is a picture you can see at once, and also a Path other nodes can follow.

| | |
| --- | --- |
| Family | Curves & Paths |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Select this node and tap the picture to add points one after another. Drag a point to move it.
2. Tap point 1 again (or tick "Close the loop") to join the end back to the start. Choose Smooth or Sharp corners.
3. Wire the Image output on top of your picture to see the line, or wire the Path output into a node that follows paths.

## In more detail

Tap points on the picture to draw a curve or a loop. The line shows as a picture, and the same shape goes out as a Path that other nodes can follow.

## Settings

- **Points**: List of [x, y] pairs from 0 to 1. Tap the picture to place them instead of typing.
- **Close the loop**: The last point flows back to the first. A switch, off to start with.
- **Corners**: Choices: Smooth; Sharp. Starts as Smooth.
- **Line color**: Wire a picture to color the line pixel by pixel. Less opacity makes the line see-through. A color, starting at #ffd14a.
- **Line width**: Starts at 4 pixels. Goes from 0.5 to 200.

## Wires in

- [Size from](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Line](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Path](https://github.com/GustafMos/rsmps/wiki/Path-wire): A curve or route through space (drawn on the picture or a 3D path) that things can follow.

## Connect next

- [Roto Shape](https://github.com/GustafMos/rsmps/wiki/Roto-Shape)
- [Motion Path](https://github.com/GustafMos/rsmps/wiki/Motion-Path)
