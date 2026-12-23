One-click animation: outputs a number that moves between From and To and loops exactly over the project length. Wire it into any number setting.

| | |
| --- | --- |
| Family | Math & Utility |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | 4 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it. It needs no wires: it makes a number by itself.
2. Change Motion, From and To in the panel until it does what you want.
3. Use the Number output: wire it into the small socket beside any setting to make that setting follow it.

## Settings

- **Motion**: Choices: Sine; Triangle; Ramp up; Ramp down; Square; Bounce; Eased ping-pong; Steps; Smooth random wobble. Starts as Sine.
- **From**: Starts at 0. At least -1000000.
- **To**: Starts at 1. At least -1000000.
- **Repeats**: Per loop: whole numbers keep the loop seamless. Or per second. 0 = no motion. Starts at 1 cycles per loop, or per second (the unit button). Goes from 0 to 64, whole numbers only.
- **Start offset**: Shift where in the motion the loop begins (0..1). Starts at 0. Goes from 0 to 1.
- **Easing**: Reshapes the motion between From and To. Choices: Linear; Ease in; Ease out; Smooth; Overshoot; Bounce at end. Starts as Linear.
- **Number of steps**: Starts at 6. Goes from 2 to 64, whole numbers only.
- **Seed**: Starts at 1. Goes from 0 to 9999, whole numbers only.

## Wires in

Nothing goes in: this node makes its result by itself.

## Wires out

- [Number](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Motion Path](https://github.com/GustafMos/rsmps/wiki/Motion-Path)
- [MIDI Trigger](https://github.com/GustafMos/rsmps/wiki/MIDI-Trigger)
- [Beat Detector](https://github.com/GustafMos/rsmps/wiki/Beat-Detector)

## See it working

These templates use it. Open one and press play.

- **Melting Sun** (template): A glowing sun drips and melts into a warm, fading trail. Loops exactly. Swap the sun for your own picture.
- **Ball through sand** (template): A ball rolls sideways through a pile of sand and pushes it aside. Click Material Solver: the ball is ticked under Things in the way.
- **Neon tube drawing on** (template): A glowing neon tube draws itself along a spiral, over and over. Change the shape on 3D Path, the thickness and color on Tube Along Path, or draw your own path.
