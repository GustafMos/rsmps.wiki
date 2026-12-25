Lays out the pictures of each project like a magazine spread you scroll through.

| | |
| --- | --- |
| Family | Generate |
| Added in | next beta |
| Last updated | next beta |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it. It shows made-up pictures; add your own to Pictures or wire a Project List into Projects.
2. Drag Position: 0 shows the first project, 1 the second.
3. Wire Page Input Visitor in, then put it over a background with Stack Layers.

## In more detail

The pictures of each project as a loose column that scrolls up and down like a magazine page: one group for each project, see-through everywhere else. Without pictures it shows made-up ones.

## Settings

- **Pictures**: The main picture of each project. Your own files: drop them on the node or choose them here.
- **Stills**: More pictures of each one, in one list: they fill the small places. Your own files: drop them on the node or choose them here.
- **Position**: Which group stands in the picture: 0 is the first, 1 the second. Starts at 0. At least -100000.
- **Pictures each**: A project with fewer pictures has fewer places. A tall screen shows three at most. Starts at 3. Goes from 1 to 4, whole numbers only.
- **Size**: Starts at 1. Goes from 0.3 to 1.6.
- **Distance**: Window heights between two groups. Starts at 1.25. Goes from 0.4 to 4.
- **Depth drift**: Small pictures move faster than the big one while scrolling. Starts at 0.35. Goes from 0 to 1.
- **Shadow**: A soft shadow below each picture. Starts at 0.25. Goes from 0 to 1.
- **Tall: big picture**: The shape of the big picture on a tall screen, such as a phone. Choices: 4:5; 1:1; 16:9. Starts as 4:5.
- **Mirror every other**: A switch, on to start with.
- **Loop**: After the last group comes the first again. A switch, on to start with.
- **Open**: The column fades and slides up out of the way while a project opens. Starts at 0. Goes from 0 to 1.
- **Pointer X** _(advanced)_: Shifts the small pictures a little. Starts at 0. Goes from -1 to 1.
- **Pointer Y** _(advanced)_: Starts at 0. Goes from -1 to 1.
- **Still counts** _(advanced)_: How many stills each picture has, in order, like 3 4 2. Text.
- **Subjects** _(advanced)_: Where the subject is in each picture, then in each still, from the left and from the top: 0.53 0.27, 0.22 0.42, - (a dash = the middle). The crop keeps it in view. Text.

## Wires in

- [Visitor](https://github.com/GustafMos/rsmps/wiki/Visitor-wire) _(optional)_: Everything the visitor of a web page does, from Page Input (scroll, pointer, taps, open projects), on one wire.
- [Projects](https://github.com/GustafMos/rsmps/wiki/Projects-wire) _(optional)_: The projects of a website (titles, words, tags, pictures), from a Project List, on one wire.

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Page Input](https://github.com/GustafMos/rsmps/wiki/Page-Input)
- [Stack Layers](https://github.com/GustafMos/rsmps/wiki/Stack-Layers)
- [Disc Gallery](https://github.com/GustafMos/rsmps/wiki/Disc-Gallery)
- [Look Slider](https://github.com/GustafMos/rsmps/wiki/Look-Slider)
