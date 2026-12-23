Draws a fading trail behind each tracked region, showing where it has been.

| | |
| --- | --- |
| Family | Detect & Track |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.90.0-beta.45](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.45) (2026-12-22) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire your picture into Picture.
2. Wire tracked regions (a Detect node, then Track) into Regions (boxes): Track gives each thing one color and one trail.
3. Set how long the trail is.

## Needs to be wired

- **Picture** _(needed)_: The picture to draw the trails on.
- **Regions (boxes)** _(needed)_: Tracked regions: from a Detect node and Track.

## In more detail

Draws motion trails behind tracked regions: a fading line, dots or ghost boxes through where each region was over the last few frames. Use Track first so each object keeps one id and one color. In a looping project the trail wraps around the loop.

## Settings

- **Style**: Choices: Line along the path; Dots; Ghost boxes. Starts as Line along the path.
- **Trail length**: In samples. Starts at 12. Goes from 1 to 60, whole numbers only.
- **Sample spacing**: In frames. Starts at 1. Goes from 1 to 30, whole numbers only.
- **Fade per sample**: Each older sample is this much as strong as the one after it. Starts at 0.88. Goes from 0.1 to 1.
- **Line width**: Starts at 4 pixels. Goes from 0.5 to 100.
- **Color**: Wire a picture to paint the trails pixel by pixel (when Color per id is off). A color, starting at #ffd940.
- **Color per id**: A switch, on to start with.
- **Palette**: A list of colors (8 to start with).
- **Overlay only**: Transparent background. A switch, off to start with.
- **Live delay** _(advanced)_: On a live source: By pictures counts drawn pictures, so the delay grows when the computer is slow. By the clock keeps the delay the same in seconds and gets choppier instead. Choices: By pictures; By the clock. Starts as By pictures.

## Wires in

- [Picture](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [Regions (boxes)](https://github.com/GustafMos/rsmps/wiki/Regions-wire) _(needed)_: Areas found in the picture (such as faces or objects), each with a box.

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Tracker](https://github.com/GustafMos/rsmps/wiki/Tracker)
- [Detect Motion](https://github.com/GustafMos/rsmps/wiki/Detect-Motion)
- [Region Overlay](https://github.com/GustafMos/rsmps/wiki/Region-Overlay)
