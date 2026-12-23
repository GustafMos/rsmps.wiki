Makes funny face distortions, like the big-eyes and swirl filters in selfie apps, on every face found in the picture.

| | |
| --- | --- |
| Family | Detect & Track |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire your picture into Picture.
2. Add Face Tracker, wire the same picture into it, then wire its Faces into Faces.
3. Pick an Effect. Turn Strength up for more, and Size to cover more of the face.

## Needs to be wired

- **Picture** _(needed)_: The picture with faces in it.
- **Faces** _(needed)_: Where the faces are: they come from Face Tracker.

## In more detail

Funny face filters: blow up the eyes or mouth, shrink or swell the whole face, stretch, squish or swirl it. It warps every face that Face Tracker found, and leaves the rest of the picture alone.

## Settings

- **Effect**: Choices: Big eyes (Blows up each eye, like a cartoon); Big mouth (Blows up the mouth); Tiny face (Pinches the whole face toward its middle, so it looks tiny and far away); Big head (Swells the whole face like a balloon); Stretch (Makes the face taller and longer); Squish (Makes the face wider and shorter); Swirl (Twists the face around the nose). Starts as Big eyes.
- **Strength**: How much the face is changed. 0 changes nothing. Starts at 0.5. Goes from 0 to 1.
- **Size**: How much of the face is affected. Bigger reaches further around it. Starts at 1. Goes from 0.3 to 3.
- **Red**: A switch, on to start with.
- **Green**: A switch, on to start with.
- **Blue**: A switch, on to start with.
- **Alpha**: A switch, on to start with.
- **Brightness from**: 0 to 1 = everything. 0 to 0.3 = only the shadows. 0.7 to 1 = only the highlights. Starts at 0. Goes from 0 to 1.
- **Brightness to**: 0 to 1 = everything. 0 to 0.3 = only the shadows. Starts at 1. Goes from 0 to 1.
- **Softness**: How gently the edge of the brightness range fades. Starts at 0.05. Goes from 0 to 0.5.
- **Invert**: Flip what is affected: the brightness range and the mask. A switch, off to start with.
- **Mix**: Starts at 1. Goes from 0 to 1.

## Wires in

- [Picture](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [Faces](https://github.com/GustafMos/rsmps/wiki/Regions-wire) _(needed)_: Areas found in the picture (such as faces or objects), each with a box.
- [Mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire) _(optional)_: A black and white picture that says where an effect applies (white = yes).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Face Tracker](https://github.com/GustafMos/rsmps/wiki/Face-Tracker)
- [Stamp On Regions](https://github.com/GustafMos/rsmps/wiki/Stamp-On-Regions)
- [Effects On Regions](https://github.com/GustafMos/rsmps/wiki/Effects-On-Regions)

## See it working

These templates use it. Open one and press play.

- **Face filter (big eyes)** (template): Finds every face in your photo or clip and blows up the eyes, like a selfie-app filter. Pick other effects in Face Warp.
