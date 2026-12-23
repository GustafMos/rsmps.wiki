Fog and mist in your 3D scene. Alone it shows soft mist drifting over the floor; with a picture and its Depth wired in, it fogs that picture by distance so far things fade away.

| | |
| --- | --- |
| Family | Fire, Smoke & Water |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.90.0-beta.18](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.18) (2026-12-14) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it. Mist already drifts over the floor (y = -1, where a default 3D Object stands) on a clear background. Put it in a Stack above other layers to see through it.
2. To fog a 3D scene the easy way: right-click Fog and choose "Put in a 3D Scene"; it is then drawn inside the scene with its Camera. The older way: wire a 3D Object's (or Water Surface's) Image into Picture and its Depth into Depth, with the same Camera on all of them. Far things fade into the fog. With a Picture but no Depth, the whole picture is fogged evenly.
3. Pick a Look: Morning mist, Thick fog, Ground mist, Haze, Spooky, or Custom. Density is how thick it is, Height how high it reaches, Distance how far until things are lost in it. Wind moves the patches (0 = still fog).
4. Advanced: Light shafts make a glow where you look toward the light. Quality sets how finely the fog is drawn: Phone-friendly is light enough for real time.

## In more detail

Soft fog and drifting mist for a 3D scene, in real time. Add it alone and mist drifts over the floor, on a clear background you can Stack over anything. Wire a 3D Object's picture and Depth into it and far things fade into the fog. Pick a Look: Morning mist, Thick fog, Ground mist, Haze or Spooky. Light shafts glow where you look toward the light.

## Settings

- **Look**: What kind of fog. Morning mist is soft and low, Thick fog swallows the distance, Ground mist hugs the floor, Haze is thin and everywhere, Spooky is dark and greenish. Custom lets you choose the color and patchiness. Choices: Morning mist; Thick fog; Ground mist; Haze; Spooky; Custom. Starts as Morning mist.
- **Density**: How thick the fog is. 1 is the look as it comes, 0 is no fog at all. Starts at 1. Goes from 0 to 3.
- **Height**: How high the fog reaches up from the floor. 1 is the look as it comes; lower hugs the ground, higher fills the air. Starts at 1. Goes from 0.1 to 6.
- **Distance**: How far away things get lost in the fog. Lower makes things vanish sooner. 1 is the look as it comes. Starts at 1. Goes from 0.2 to 4.
- **Color**: The color of the fog. A color, starting at #dbe3f0.
- **Wind**: How fast the patches drift along. 0 keeps the fog still. Starts at 0.4. Goes from 0 to 5.
- **Wind direction**: 0 drifts to the right, 90 drifts away from the camera, 180 to the left, -90 toward the camera. Starts at 0 degrees. Goes from -180 to 180.
- **Patchiness** _(advanced)_: 0 is even fog, 1 is clumps of fog with gaps between. Starts at 0.6. Goes from 0 to 1.
- **Detail** _(advanced)_: How much fine wispy texture the patches have. Starts at 0.5. Goes from 0 to 1.
- **Light shafts** _(advanced)_: The glow and light rays you see when you look toward the light. 0 is none. Starts at 0.6. Goes from 0 to 2.
- **Shaft strength** _(advanced)_: Makes the light glow stronger or weaker than the look has it. 0 turns it off. Starts at 1. Goes from 0 to 3.
- **Light direction** _(advanced)_: Which way the light shines from, left to right around you. 0 is from behind the camera, 180 is from far behind the scene (so you look into it). Starts at 160 degrees. Goes from -180 to 180.
- **Light height** _(advanced)_: How high the light is. Low is like a sunrise. Starts at 22 degrees. Goes from -90 to 90.
- **Light from camera** _(advanced)_: When the wired camera knows the light of the room (the World AR Camera with "Match the room's light"), use it instead of the light below. No effect with other cameras. A switch, on to start with.
- **Ambient light** _(advanced)_: Starts at 0.35. Goes from 0 to 1.
- **Floor height** _(advanced)_: Where the fog lies. Up is positive. The default -1 is the bottom of a default 3D Object. Starts at -1. Goes from -50 to 50.
- **Start distance** _(advanced)_: Nothing closer to the camera than this is fogged. Starts at 0. Goes from 0 to 50.
- **Quality** _(advanced)_: How finely the fog is drawn. Phone-friendly plays in real time on a phone. Normal and High look smoother and slower. Choices: Phone-friendly; Normal; High. Starts as Phone-friendly.

## Wires in

- [Picture](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).
- [Depth](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).
- [Camera](https://github.com/GustafMos/rsmps/wiki/Camera-wire) _(optional)_: A 3D camera: the point of view, field of view and what it carries with it.

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [3D Model](https://github.com/GustafMos/rsmps/wiki/3D-model-wire): A real 3D model made of meshes.
- [Points](https://github.com/GustafMos/rsmps/wiki/Points-wire): A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.

## Connect next

- [3D Object](https://github.com/GustafMos/rsmps/wiki/3D-Object)
- [Water Surface](https://github.com/GustafMos/rsmps/wiki/Water-Surface)
- [Liquid 3D](https://github.com/GustafMos/rsmps/wiki/Liquid-3D)
- [3D Camera](https://github.com/GustafMos/rsmps/wiki/3D-Camera)
