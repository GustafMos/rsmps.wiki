Plays your points as a sound. On an oscilloscope set to XY, the sound draws the points, one after another in their order.

| | |
| --- | --- |
| Family | Audio Source |
| Added in | [0.90.0-beta.23](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.23) (2026-12-15) |
| Last updated | [0.90.0-beta.23](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.23) (2026-12-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire points into Points. A circle of points or a path works best (Connect Points can order loose points into a line).
2. Wire Sound into an Audio Out to hear it, and into an Oscilloscope set to Stereo XY to see it drawn.
3. Pitch is how many times a second the drawing is traced: higher is a higher sound. Volume is how loud and how big.

## Needs to be wired

- **Points** _(needed)_: Wire points in: from To Points, Audio to Points, a path or a shape.

## In more detail

Plays points as a sound that draws them on an oscilloscope. Left sound = across, right sound = up and down, in the order of the points.

## Settings

- **Pitch**: How many times a second the whole drawing is traced. It is the pitch you hear. Many points trace with a rougher sound. Starts at 110 Hz. Goes from 20 to 1000.
- **Volume**: How loud the sound is, and how big the drawing is on the scope. Starts at 0.8. Goes from 0 to 1.
- **Fill the scope** _(advanced)_: On: the drawing is centred and scaled to fill the scope. Off: it keeps its size in the scene (see Scene reach). A switch, on to start with.
- **Scene reach** _(advanced)_: How far from the middle of the scene is the edge of the scope. 2 matches Audio to Points at its normal Size. Starts at 2. Goes from 0.1 to 100.

## Wires in

- [Points](https://github.com/GustafMos/rsmps/wiki/Points-wire) _(needed)_: A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.

## Wires out

- [Sound](https://github.com/GustafMos/rsmps/wiki/Sound-wire): Sound.

## Connect next

- [Outlines to Audio](https://github.com/GustafMos/rsmps/wiki/Outlines-to-Audio)
- [Audio to Points](https://github.com/GustafMos/rsmps/wiki/Audio-to-Points)
- [Oscilloscope](https://github.com/GustafMos/rsmps/wiki/Oscilloscope)
- [Audio Output](https://github.com/GustafMos/rsmps/wiki/Audio-Output)
- [Connect Points](https://github.com/GustafMos/rsmps/wiki/Connect-Points)
