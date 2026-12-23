Makes one point for every note being held. The point sits across by pitch and up by how hard the key was pressed, and carries Pitch, Velocity and Held.

| | |
| --- | --- |
| Family | Points |
| Added in | [0.90.0-beta.23](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.23) (2026-12-15) |
| Last updated | [0.90.0-beta.23](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.23) (2026-12-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire notes (a MIDI Keyboard, a MIDI Device or an Audio Timeline) into Notes. Nothing shows until a key is down.
2. Select the MIDI Keyboard and press keys: a point appears for each and disappears when you let go.
3. Wire Points into Draw Points to see them, or into Copy to Points to grow a shape on every key.

## Needs to be wired

- **Notes** _(needed)_: Wire the notes into Notes: a MIDI Keyboard, a MIDI Device or an Audio Timeline.

## In more detail

Makes one point for every key you hold down: across by pitch, up by how hard you pressed. Pressing keys makes points appear.

## Settings

- **Lowest note**: The note that sits at the left edge. Starts at 48. Goes from 0 to 126, whole numbers only.
- **Highest note**: The note that sits at the right edge. Starts at 84. Goes from 1 to 127, whole numbers only.
- **Size**: How big the spread is in the scene. 2 is as wide as a picture turned into points. Starts at 2. Goes from 0.1 to 20.

## Wires in

- [Notes](https://github.com/GustafMos/rsmps/wiki/Notes-MIDI-wire) _(optional)_: Musical notes (MIDI).

## Wires out

- [Points](https://github.com/GustafMos/rsmps/wiki/Points-wire): A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.
- [Picture](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [MIDI to Numbers](https://github.com/GustafMos/rsmps/wiki/MIDI-to-Numbers)
- [MIDI Keyboard](https://github.com/GustafMos/rsmps/wiki/MIDI-Keyboard)
- [Draw Points](https://github.com/GustafMos/rsmps/wiki/Draw-Points)
- [Copy to Points](https://github.com/GustafMos/rsmps/wiki/Copy-to-Points)
