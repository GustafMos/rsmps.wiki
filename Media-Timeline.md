A small video editor: arranges the clips you wire into it on tracks and gives you one picture and one sound.

| | |
| --- | --- |
| Family | Time |
| Added in | [0.5.0](https://github.com/GustafMos/rsmps/releases/tag/v0.5.0) (2026-11-16) |
| Last updated | [0.90.0-beta.46](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.46) (2026-12-22) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire your video clips into Clips and your sounds into Sounds. Each new wire goes on the end.
2. Arrange, trim, fade and layer them in the editor (Open editor).
3. For your own transition, build it from Outgoing, Incoming and Progress and wire the result into Transitions.
4. Wire Image and Sound into your output.

## Needs to be wired

- **Clips** _(needed)_: The video clips to arrange.

## In more detail

A small video editor: arrange the clips wired into it on tracks (trim, move, fade, cross-dissolve) and get one picture and one sound out. Can set the length of the whole project.

## Settings

- **Edit**: The clips on the tracks. Edited in the editor (Open editor in the inspector).
- **Set project length**: The whole project (playback and export) becomes exactly as long as this edit. A switch, off to start with.
- **Fit to loop**: Rounds the project length to the nearest whole number of loops, so repeating things end cleanly. Needs a Loop length that is different from the project length. A switch, off to start with.
- **Clip fit**: Choices: Fit inside; Fill; Stretch. Starts as Fit inside.
- **Background**: Shown where no clip covers the frame. Transparent by default. Wire a picture to paint it pixel by pixel. A color, starting at #000000.

## Wires in

- [Clips](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video). Takes several wires.
- [Sounds](https://github.com/GustafMos/rsmps/wiki/Sound-wire) _(optional)_: Sound. Takes several wires.
- [Transitions](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video). Takes several wires.

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Sound](https://github.com/GustafMos/rsmps/wiki/Sound-wire): Sound.
- [Outgoing](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Incoming](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Progress](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Media In](https://github.com/GustafMos/rsmps/wiki/Media-In)
- [Output](https://github.com/GustafMos/rsmps/wiki/Output)

## See it working

These templates use it. Open one and press play.

- **Cut with a custom transition** (template): Two clips on a Media Timeline with an iris transition on the cut, built in its own frame. Put your clips in place of the two pictures.
