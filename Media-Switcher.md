Shows one picture out of many, chosen by a number.

| | |
| --- | --- |
| Family | Input |
| Added in | next beta |
| Last updated | next beta |
| Used in | 3 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it. Without files it shows made-up pictures.
2. Add your pictures to Media, then drag Index to step through them.
3. Press Make depth maps in the Inspector for a depth map of every picture, wired in where one is used.
4. Wire Page Input Section into Index, so every section of a page shows the next one.

## In more detail

Holds a list of pictures or videos and shows the one a number asks for. Next is the one after it, so a passage can prepare what comes. With no files it shows made-up pictures. Make depth maps makes a depth map for each picture (a video: of its first frame).

## Settings

- **Media**: Your own files: drop them on the node or choose them here.
- **Index**: Which one: 0 is the first. It wraps around, and parts of a number are dropped. Starts at 0. At least -100000.
- **Without files**: What shows while no files are added. Depth maps match the made-up pictures, for a second switcher that feeds a Depth map input. Choices: Made-up pictures; Made-up depth maps. Starts as Made-up pictures.
- **Full resolution**: Off: files larger than the project frame are read at project size. A switch, off to start with.

## Wires in

- [Projects](https://github.com/GustafMos/rsmps/wiki/Projects-wire) _(optional)_: The projects of a website (titles, words, tags, pictures), from a Project List, on one wire.

## Wires out

- [Picture](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Next](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Page Input](https://github.com/GustafMos/rsmps/wiki/Page-Input)
- [Depth Flight](https://github.com/GustafMos/rsmps/wiki/Depth-Flight)
- [Media In](https://github.com/GustafMos/rsmps/wiki/Media-In)
- [Subject Points](https://github.com/GustafMos/rsmps/wiki/Subject-Points)

## See it working

These templates use it. Open one and press play.

- **Fall through pictures** (template): Scroll down and fall through your pictures: cloud gathers, each turns sharp, and you fly through it into the next.
- **Live portfolio page** (template): A whole portfolio website you fall through: your name, your projects over the moving pictures, a page for each, a drifting index and an About page. Press Export website.
- **Two faces** (template): A website where a cloud of soft discs turns from one of your pictures into the next as you scroll. Press Export website.
