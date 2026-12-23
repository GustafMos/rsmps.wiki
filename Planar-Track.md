Follows a flat surface through a clip, so that a picture or a mask can stick to it.

| | |
| --- | --- |
| Family | Detect & Track |
| Added in | [0.90.0-beta.45](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.45) (2026-12-22) |
| Last updated | [0.90.0-beta.45](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.45) (2026-12-22) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire the video into Image.
2. Drag the four corners on the picture onto a flat surface, on a frame where it shows well.
3. Press Track once in its settings: every frame is followed and saved.
4. Press Put a picture on it.

## Needs to be wired

- **Image** _(needed)_: The video with the surface.

## In more detail

Follows a flat surface (a screen, a wall, a sign, a book cover) through a clip. Put the four corners on the surface, press Track once (no AI, nothing leaves your device), and Match Move can pin a picture or a mask onto it.

## Settings

- **Corners**: Four [x, y] points from 0 to 1 of the frame: top-left, top-right, bottom-right, bottom-left. Drag the handles on the picture instead of typing.
- **Corners frame** _(advanced)_: The frame the corners were placed on, counted from 0. Dragging a corner sets it. Starts at 0. At least 0.
- **Show outline**: Draws the surface on the Image output, to check the track. A switch, on to start with.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [Ignore](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire) _(optional)_: A black and white picture that says where an effect applies (white = yes).

## Wires out

- [Plane](https://github.com/GustafMos/rsmps/wiki/Plane-tracked-surface-wire): Where a flat surface (a screen, a wall) is in a video frame, from Planar Track.
- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Match Move](https://github.com/GustafMos/rsmps/wiki/Match-Move)
- [Corner Pin](https://github.com/GustafMos/rsmps/wiki/Corner-Pin)
- [Stabilize](https://github.com/GustafMos/rsmps/wiki/Stabilize)

## See it working

These templates use it. Open one and press play.

- **Replace a screen** (template): A picture sticks to a surface in a handheld clip. Swap the clip for your video, put the Planar Track corners on the screen and press Track.
