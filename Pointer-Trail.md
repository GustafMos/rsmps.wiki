Draws where the pointer has been as a push map for smoke and particles.

| | |
| --- | --- |
| Family | Web |
| Added in | next beta |
| Last updated | next beta |
| Used in | 2 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it. A gentle made-up stroke moves by itself in the editor.
2. Wire Push map into the Push map of Cloud Tunnel or Depth Flight.
3. Raise Size or Strength if the push is hard to see. On a web page wire Page Input Visitor in for taps.

## In more detail

The pointer of a web page as a small map: where it has been, fading, and which way it moved. Wire it into a Push map to push smoke and particles. In the editor a gentle made-up stroke draws it.

## Settings

- **Live tick**: Text.
- **Size**: Part of the picture height. Starts at 0.11. Goes from 0.03 to 0.4.
- **Strength**: Starts at 1. Goes from 0 to 3.
- **Taps** _(advanced)_: Wire Page Input Taps: each time it counts up, a burst goes out at Tap X and Tap Y. Starts at 0. At least 0.
- **Tap X** _(advanced)_: Wire Page Input Tap X. Starts at 0. Goes from -1 to 1.
- **Tap Y** _(advanced)_: Wire Page Input Tap Y. Starts at 0. Goes from -1 to 1.
- **Fade speed**: How fast the mark goes away. Starts at 0.3. Goes from 0.05 to 4.

## Wires in

- [Visitor](https://github.com/GustafMos/rsmps/wiki/Visitor-wire) _(optional)_: Everything the visitor of a web page does, from Page Input (scroll, pointer, taps, open projects), on one wire.

## Wires out

- [Push map](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Page Input](https://github.com/GustafMos/rsmps/wiki/Page-Input)
- [Cloud Tunnel](https://github.com/GustafMos/rsmps/wiki/Cloud-Tunnel)
- [Depth Flight](https://github.com/GustafMos/rsmps/wiki/Depth-Flight)

## See it working

These templates use it. Open one and press play.

- **Fall through pictures** (template): Scroll down and fall through your pictures: cloud gathers, each turns sharp, and you fly through it into the next.
- **Live portfolio page** (template): A whole portfolio website you fall through: your name, your projects over the moving pictures, a page for each, a drifting index and an About page. Press Export website.
