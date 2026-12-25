Flies you through rooms that sit inside each other’s screens, for ever.

| | |
| --- | --- |
| Family | Generate |
| Added in | next beta |
| Last updated | next beta |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it: three made-up rooms appear. Drag Position to fly into the screen.
2. Wire Room Sets into Rooms, in the order you want to visit them.
3. Wire Page Input Visitor in for a web page, or an animated number into Position for a video.
4. On a web page, wall pictures open their project, the screen flies in, and a tapped figure hops.

## In more detail

A room with a screen in its back wall, and inside the screen the next room, and so on for ever. Position flies you in without a seam: 1 is the second room. Nothing wired shows three made-up rooms.

## Settings

- **Position**: How many rooms you have flown through. 0.5 is half way into the first screen; it goes round after the last room. Starts at 0. At least -100000.
- **Speed**: Rooms per second: widens the view and draws streaks. Wire Page Input Scroll speed. Starts at 0. Goes from -20 to 20.
- **Pointer X**: Looks left and right. Starts at 0. Goes from -2 to 2.
- **Pointer Y**: Looks up and down. Starts at 0. Goes from -1 to 1.
- **Sit down**: 1 sits you in front of the screen of the room you are in. Starts at 0. Goes from 0 to 1.
- **Screen picture**: Which wall picture that screen shows. Starts at 0. At least 0.
- **Things arrive**: Fade in: figures, titles and wall pictures come up softly, and fade out as you pass them. Choices: Pop in; Fade in. Starts as Pop in.
- **Fade time**: How long a thing takes to come up. Starts at 1.6 seconds. Goes from 0.2 to 6.
- **Glass** _(advanced)_: Starts at 1. Goes from 0 to 2.
- **Ripple** _(advanced)_: The wave just after you pass through the glass. Starts at 1. Goes from 0 to 2.
- **Sway** _(advanced)_: The camera breathing and the decor moving. Starts at 1. Goes from 0 to 3.
- **Streaks** _(advanced)_: Speed lines and colour split. Starts at 1. Goes from 0 to 2.
- **Vignette** _(advanced)_: Starts at 1. Goes from 0 to 3.
- **Grain** _(advanced)_: Starts at 1. Goes from 0 to 4.
- **View angle** _(advanced)_: 0 = the usual one: 40 degrees wide screens, 56 tall ones. Starts at 0. Goes from 0 to 80.
- **Taps** _(advanced)_: Wire Page Input Taps: a tapped figure hops. Starts at 0. At least 0.
- **Tapped thing** _(advanced)_: Wire Page Input Tapped thing. Starts at -1. At least -1.
- **Live tick**: Text.

## Wires in

- [Visitor](https://github.com/GustafMos/rsmps/wiki/Visitor-wire) _(optional)_: Everything the visitor of a web page does, from Page Input (scroll, pointer, taps, open projects), on one wire.
- [Rooms](https://github.com/GustafMos/rsmps/wiki/Room-wire) _(optional)_: One room as settings, from a Room Set (wire it into Nested Rooms). Takes several wires.

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Room Set](https://github.com/GustafMos/rsmps/wiki/Room-Set)
- [Page Input](https://github.com/GustafMos/rsmps/wiki/Page-Input)
- [Page](https://github.com/GustafMos/rsmps/wiki/Page)

## See it working

These templates use it. Open one and press play.

- **Endless rooms** (template): A website where you scroll into the screen of one little room and arrive in the next, for ever. Three made-up rooms; press Export website.
