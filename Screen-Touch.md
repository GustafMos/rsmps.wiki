Tells you where fingers touch the screens of a Screen Wall, so a picture can follow a finger or react to a tap, even from one phone to the next.

| | |
| --- | --- |
| Family | Input |
| Added in | [0.90.0-beta.40](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.40) (2026-12-21) |
| Last updated | [0.90.0-beta.46](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.46) (2026-12-22) |
| Used in | 1 built-in template or preset |

## Known limitations

- Touches are live only: an export has none.

## How to use

1. Make a Screen Wall with a picture wired in and join your screens to it. Or open the Screen Wall panel and press Add touch input: it builds this whole chain with a ring that follows your finger.
2. Wire the Screen Wall's Touches into Touches here (or pick the wall in this node's panel, which makes that wire). With only one wall it is wired as you add this node.
3. Touch any screen. Wire Position into the Position of a Shape or any 2D position, Touching into anything that should act while a finger is down, and Tap into anything that should happen on a quick tap.
4. Wire the same picture that goes into the Screen Wall into Picture, so positions line up with it even when the wall has a different shape than the picture.

## In more detail

Where fingers touch the screens of a Screen Wall (phones, tablets, monitors), as positions on the wall's picture. Wire Position into a shape and it follows the finger across every screen. Several fingers and several screens work at once.

## Settings

- **Screen Wall room**: Text.
- **Live tick**: Text.
- **Advanced outputs**: Shows Touches (every finger as a point) and the finger count. A switch, off to start with.

## Wires in

- [Touches](https://github.com/GustafMos/rsmps/wiki/Points-wire) _(optional)_: A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.
- [Picture](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Position](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Touching](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Tap (1 for a moment)](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Touches](https://github.com/GustafMos/rsmps/wiki/Points-wire): A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.
- [Finger count](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Screen Wall](https://github.com/GustafMos/rsmps/wiki/Screen-Wall)
- [Phone Link](https://github.com/GustafMos/rsmps/wiki/Phone-Link)
- [Shape](https://github.com/GustafMos/rsmps/wiki/Shape)

## See it working

These templates use it. Open one and press play.

- **Touch the wall** (template): Touch any phone, tablet or monitor of a Screen Wall and a ring follows your finger across all the screens. Scan the code on each screen, then touch one.
