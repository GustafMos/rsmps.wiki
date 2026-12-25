Swipes between several looks of one picture, like the filters of a camera app.

| | |
| --- | --- |
| Family | Composite |
| Added in | next beta |
| Last updated | next beta |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire the plain picture into Looks, then one more wire for each look, such as the same picture through Dither.
2. Drag Index: 0 is the first look, 0.5 is half way to the second.
3. On a web page wire Page Input Visitor in: sideways swipes turn the looks.

## Needs to be wired

- **Looks** _(needed)_: Wire pictures here: the plain one first.

## In more detail

Several looks of the same picture, wiped sideways like photo filters, with a seam like a thin glass lens. Only the look or two looks you can see are worked out.

## Settings

- **Index**: Which look: 0 is the first wire. In between, the next one comes in from the right. It wraps round. Starts at 0. At least -100000.
- **Seam**: How much the seam looks like a thin glass lens. None at whole numbers. Starts at 0.5. Goes from 0 to 1.
- **Seam tilt**: Degrees. Starts at 6. Goes from -30 to 30.
- **Back to plain**: Fades back to the first look, such as while a project is open. Starts at 0. Goes from 0 to 1.

## Wires in

- [Visitor](https://github.com/GustafMos/rsmps/wiki/Visitor-wire) _(optional)_: Everything the visitor of a web page does, from Page Input (scroll, pointer, taps, open projects), on one wire.
- [Looks](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video). Takes several wires.

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Page Input](https://github.com/GustafMos/rsmps/wiki/Page-Input)
- [Stack Layers](https://github.com/GustafMos/rsmps/wiki/Stack-Layers)
- [Picture Column](https://github.com/GustafMos/rsmps/wiki/Picture-Column)
