Removes a masked thing from a video, using what other moments of it show there.

| | |
| --- | --- |
| Family | Composite |
| Added in | [0.90.0-beta.46](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.46) (2026-12-22) |
| Last updated | [0.90.0-beta.46](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.46) (2026-12-22) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire the video into Video, and into Area to remove a mask that moves with the thing (AI Mask, or a keyed shape).
2. Camera moving? Wire the Plane of a Planar Track of what is behind it into Surface behind.
3. Play it. A smudge means no frame within Reach shows that spot: raise Reach.

## Needs to be wired

- **Video** _(needed)_: The video.
- **Area to remove** _(needed)_: White over the thing to remove.

## In more detail

Removes a masked thing from a video. What is behind it is borrowed from other moments of the same video that show it, so grain and detail stay; only what no moment shows is filled from the surroundings. For a moving camera, wire the Plane of a Planar Track.

## Settings

- **Reach**: How far before and after each frame to look for what is behind, in seconds. Starts at 1 seconds. Goes from 0.04 to 10.
- **Frames to try** _(advanced)_: How many other frames are looked at within the reach. The preview tries at most 4; the export tries all. Starts at 8. Goes from 2 to 24, whole numbers only.
- **Not shown**: What to do where no frame shows what is behind, for example under a mask that never moves off that spot. Choices: Inpaint; Leave as is; Transparent. Starts as Inpaint.
- **Grow mask** _(advanced)_: Expands the mask first, so halos and soft edges of the thing are not left or copied. Starts at 4 pixels. Goes from 0 to 200.
- **Seam feather** _(advanced)_: Starts at 2 pixels. Goes from 0 to 100.
- **Match light** _(advanced)_: Brightens or darkens the borrowed patch to fit its surroundings. A switch, on to start with.

## Wires in

- [Video](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [Area to remove](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire) _(needed)_: A black and white picture that says where an effect applies (white = yes).
- [Surface behind](https://github.com/GustafMos/rsmps/wiki/Plane-tracked-surface-wire) _(optional)_: Where a flat surface (a screen, a wall) is in a video frame, from Planar Track.

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Missing](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).

## Connect next

- [Inpaint](https://github.com/GustafMos/rsmps/wiki/Inpaint)
- [Planar Track](https://github.com/GustafMos/rsmps/wiki/Planar-Track)

## See it working

These templates use it. Open one and press play.

- **Paint out a passer-by** (template): Something crosses a wall and Paint Out removes it, using what other frames show there. Click the Before node to see it with the ball. Swap in your video and a mask that moves with the thing.
