Puts a grid of points on a picture (as a flat sheet in 3D) or around a 3D model. Moving the points in 3D bends it: the picture can fold over itself.

| | |
| --- | --- |
| Family | Transform |
| Added in | [0.90.0-beta.34](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.34) (2026-12-16) |
| Last updated | [0.90.0-beta.34](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.34) (2026-12-16) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image (or a 3D model into 3D Model), or press Continue in 3D on a Mesh Warp. The picture shows at once, with a grid of points.
2. Drag a point to move it. Switch on Depth and drag a point up or down to push or pull it, or turn on Orbit view, look from the side and drag again.
3. Switch on Proportional Edit so a dragged point softly pulls its neighbours along. Press Key to animate: move the play-head, drag the points, and each new shape is saved as a key.
4. Wire the 3D Model output into a 3D Scene to place the bent result, or wire a Camera in to look from somewhere else.

## In more detail

Bend a picture or a 3D model with a cage of points you drag in 3D: wrap a picture over itself, fold it, or bend a model.

## Settings

- **Columns**: Points across. A picture takes 2 to 12; a 3D model takes 2 to 6 (more is held at 6). Starts at 4. Goes from 2 to 12, whole numbers only.
- **Rows**: Points down. A picture takes 2 to 12; a 3D model takes 2 to 6 (more is held at 6). Starts at 4. Goes from 2 to 12, whole numbers only.
- **Layers** _(advanced)_: Points front to back. Only a 3D model uses it; a picture is one layer. Starts at 3. Goes from 2 to 6, whole numbers only.
- **Cage**: Layers of rows of [x, y, z] points in scene units. Empty means a regular cage. Drag the points in the viewer instead of typing.
- **Curve**: Smooth rounds the surface through the points. Linear joins them with straight patches. Choices: Smooth; Linear. Starts as Smooth.
- **Shading**: Unlit shows the picture's own colours on both sides. Lit adds soft light so folds show their shape. A 3D model is always lit. Choices: Unlit; Lit. Starts as Unlit.
- **Show Guides**: Draws the cage lines into the picture, so you see them while lining up. A switch, off to start with.
- **Proportional Edit**: Dragging a point softly pulls the points near it along. An editing aid only: it does not change the picture by itself. A switch, off to start with.
- **Falloff**: How the pull fades with distance: Smooth (soft hill), Sphere (round, strong near the point), Root (long tail), Sharp (tight peak), Linear, Constant (all the same), Random (each point by its own random amount). Choices: Smooth; Sphere; Root; Sharp; Linear; Constant; Random. Starts as Smooth.
- **Falloff Radius**: How far the soft pull reaches, in scene units (a picture is 4 wide). The mouse wheel (or a two-finger pinch) changes it while you drag. Starts at 1.5. Goes from 0.1 to 6.
- **FOV** _(advanced)_: Lens angle of the built-in camera. Ignored when a Camera is wired in. Starts at 35 degrees. Goes from 10 to 90.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).
- [3D Model](https://github.com/GustafMos/rsmps/wiki/3D-model-wire) _(optional)_: A real 3D model made of meshes.
- [Camera](https://github.com/GustafMos/rsmps/wiki/Camera-wire) _(optional)_: A 3D camera: the point of view, field of view and what it carries with it.
- [Cage](https://github.com/GustafMos/rsmps/wiki/Points-wire) _(optional)_: A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [3D Model](https://github.com/GustafMos/rsmps/wiki/3D-model-wire): A real 3D model made of meshes.
- [Handles](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Mesh Warp](https://github.com/GustafMos/rsmps/wiki/Mesh-Warp)
- [3D Scene](https://github.com/GustafMos/rsmps/wiki/3D-Scene)
- [Corner Pin](https://github.com/GustafMos/rsmps/wiki/Corner-Pin)
- [3D Camera](https://github.com/GustafMos/rsmps/wiki/3D-Camera)
- [Mesh Keyframes](https://github.com/GustafMos/rsmps/wiki/Mesh-Keyframes)

## See it working

These templates use it. Open one and press play.

- **Mesh Warp 3D: fold a picture** (template): A picture on a sheet of points that already folds over itself. Select the Mesh Warp 3D, drag a point, then turn on Orbit view to look at the fold from the side and pull points in depth.
