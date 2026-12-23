Turns the shape of a 3D model, seen from above, into hills and dips of the land.

| | |
| --- | --- |
| Family | Terrain |
| Added in | [0.90.0-beta.15](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.15) (2026-12-14) |
| Last updated | [0.90.0-beta.50](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.50) (2026-12-22) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it: a rock is stamped into flat land so you see the idea. Wire Terrain 3D after it to see it in 3D.
2. Wire your own land into Land and a 3D Model (a Rock, a 3D Object...) into 3D Model.
3. Move it with Position X and Z, make it bigger with Size, and turn it with Turn.
4. Raise Edge blend to melt it into the land, then wire Erosion after it to weather it.

## In more detail

Presses a 3D model into a landscape, like a stamp: a rock becomes a mountain, a bowl becomes a crater. Then Erosion or Terrain Smooth can weather it. Add it and you see a rock stamped into flat land; wire your own land and model in.

## Settings

- **Position X**: Slides the stamp left or right on the land. 0 = the middle. Starts at 0. Goes from -0.5 to 0.5.
- **Position Z**: Slides the stamp toward or away from you. 0 = the middle. Starts at 0. Goes from -0.5 to 0.5.
- **Turn**: Turns the stamp round, seen from above. Starts at 0 degrees. Goes from -180 to 180.
- **Size**: How wide the stamp is, as a share of the land. Its height grows with it. Starts at 0.4. Goes from 0.05 to 1.5.
- **Height offset**: Lifts or lowers the stamp. 0 = its lowest point at the lowest ground. Starts at 0. Goes from -1 to 2.
- **Use**: Raise up copies the top of the model into the land. Press down copies its underside, like a mould. Choices: Raise up; Press down. Starts as Raise up.
- **Join**: Raise: the stamp only adds. Carve: it only digs. Replace: the land inside it becomes the stamp. Choices: Raise; Carve; Replace inside. Starts as Raise.
- **Edge blend**: 0 = a hard edge, 1 = it melts softly into the land. Starts at 0.3. Goes from 0 to 1.
- **Land width** _(advanced)_: For a model drawn to scale: how many of its units the land is wide. It then stands where the model itself is (Size and Height offset are not used). 0 = off. Starts at 0. At least 0.
- **Land height** _(advanced)_: With Land width: how many of the model's units go from the lowest ground to the highest peak. Starts at 1. At least 0.
- **Zero level** _(advanced)_: With Land width: the land height where the model's height 0 sits, such as the sea level. Starts at 0. Goes from -0.3 to 1.6.

## Wires in

- [Land](https://github.com/GustafMos/rsmps/wiki/Landscape-wire) _(optional)_: A landscape height map.
- [3D Model](https://github.com/GustafMos/rsmps/wiki/3D-model-wire) _(optional)_: A real 3D model made of meshes.

## Wires out

- [Terrain](https://github.com/GustafMos/rsmps/wiki/Landscape-wire): A landscape height map.
- [Preview](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Erosion](https://github.com/GustafMos/rsmps/wiki/Erosion)
- [Terrain 3D](https://github.com/GustafMos/rsmps/wiki/Terrain-3D)
- [Hills](https://github.com/GustafMos/rsmps/wiki/Hills)
- [Rock](https://github.com/GustafMos/rsmps/wiki/Rock)

## See it working

These templates use it. Open one and press play.

- **Mountain from a model** (template): A rock is pressed into rolling hills like a stamp, then rain weathers it into a mountain. Swap the Rock for any 3D shape, or move and size it on Terrain Stamp.
