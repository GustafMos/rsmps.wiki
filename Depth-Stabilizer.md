Makes a shaky depth picture calm and whole, and tells you how things move in it.

| | |
| --- | --- |
| Family | Composite |
| Added in | next beta |
| Last updated | next beta |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a depth picture into Depth, or press Steady this depth on Live Depth or AI Depth.
2. Raise Steady if it still shimmers. Fill holes closes the black spots of a depth camera.
3. Wire Motion into an effect that takes a flow picture, or Normals into Facing Mask.

## Needs to be wired

- **Depth** _(needed)_: Wire a depth picture into Depth

## In more detail

Calms a flickering depth picture from Live Depth, AI Depth or a depth camera, fills the black holes a depth camera leaves, and also gives how everything moves and which way each surface faces. White is near. Everything runs on your own device.

## Settings

- **Steady**: Calms flicker where nothing moves. Higher is calmer. Moving outlines stay sharp. Starts at 0.7. Goes from 0 to 0.95.
- **Fill holes**: Closes black spots inside things, where a depth camera saw nothing. A switch, on to start with.
- **Smooth**: Calms speckle between neighboring points. 0 is off. Starts at 0.3. Goes from 0 to 1.
- **Near is**: Some depth cameras show near things as black. The output is always white for near. Choices: White; Black. Starts as White.

## Wires in

- [Depth](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).

## Wires out

- [Depth](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Motion](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Normals](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Live Depth](https://github.com/GustafMos/rsmps/wiki/Live-Depth)
- [AI Depth](https://github.com/GustafMos/rsmps/wiki/AI-Depth)
- [Facing Mask](https://github.com/GustafMos/rsmps/wiki/Facing-Mask)
