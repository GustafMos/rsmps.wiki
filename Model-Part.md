Takes one part out of a 3D model so you can move, turn or resize only that part. The rest of the model stays as it was.

| | |
| --- | --- |
| Family | Generate |
| Added in | [0.90.0-beta.17](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.17) (2026-12-14) |
| Last updated | [0.90.0-beta.45](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.45) (2026-12-22) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Easiest: double-click a 3D Scene to open the 3D workspace, find the model in the list and press Pop out next to a part. This adds this node and wires it for you.
2. By hand: wire a 3D Model into 3D Model, set Part to the number of the part, then wire both the Part and the Rest output into a 3D Scene.
3. Use Move, Turn and Size here (or the handles in the 3D workspace) to change only that part.
4. To undo the split, press Merge back in the 3D workspace: the original wire comes back.

## Needs to be wired

- **3D Model** _(needed)_: Wire a 3D Model in (the 3D Model output of a 3D Object, 3D Character or 3D Modeler).

## In more detail

Pulls one part out of a 3D model (one wheel of a car, one arm of a robot) so you can move, turn or resize just that part. The Part output is the part, the Rest output is everything else. Wire both into a 3D Scene and nothing changes until you move the part.

## Settings

- **Part**: Which part to pull out: pick it from the list of the model's parts, or type its number (1 is the first). A number past the last part picks the last one. Starts at 1. Goes from 1 to 9999, whole numbers only.
- **Move X**: Scene units. Moves only this part, from where it is in the model. Starts at 0. Goes from -20 to 20.
- **Move Y**: Starts at 0. Goes from -20 to 20.
- **Move Z**: Starts at 0. Goes from -20 to 20.
- **Turn X**: Turns the part about its own middle. Starts at 0 degrees. Goes from -360 to 360.
- **Turn Y**: Starts at 0 degrees. Goes from -360 to 360.
- **Turn Z**: Starts at 0 degrees. Goes from -360 to 360.
- **Size**: 1 = as it is. 2 = twice as big, about its own middle. Starts at 1. Goes from 0.01 to 20.
- **Scale X** _(advanced)_: Makes the object longer or shorter along its own X axis (width). Size still scales all of it. Starts at 1. Goes from 0.01 to 100.
- **Scale Y** _(advanced)_: Makes the object taller or flatter along its own Y axis (height). Starts at 1. Goes from 0.01 to 100.
- **Scale Z** _(advanced)_: Makes the object deeper or thinner along its own Z axis (depth). Starts at 1. Goes from 0.01 to 100.

## Wires in

- [3D Model](https://github.com/GustafMos/rsmps/wiki/3D-model-wire) _(needed)_: A real 3D model made of meshes.

## Wires out

- [Part](https://github.com/GustafMos/rsmps/wiki/3D-model-wire): A real 3D model made of meshes.
- [Rest](https://github.com/GustafMos/rsmps/wiki/3D-model-wire): A real 3D model made of meshes.

## Connect next

- [3D Scene](https://github.com/GustafMos/rsmps/wiki/3D-Scene)
- [3D Object](https://github.com/GustafMos/rsmps/wiki/3D-Object)
- [3D Model](https://github.com/GustafMos/rsmps/wiki/3D-Model)
