Every wire carries one kind of thing. A wire only joins an output and an input of the same kind.

## All wire types

- [Picture wire](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Mask (one channel) wire](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).
- [Color list wire](https://github.com/GustafMos/rsmps/wiki/Color-list-wire): A list of colors.
- [Number wire](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Color wire](https://github.com/GustafMos/rsmps/wiki/Color-wire): One color.
- [Position (three numbers) wire](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Motion wire](https://github.com/GustafMos/rsmps/wiki/Motion-wire): Where a 3D object is and how it is turned (position, rotation, size).
- [Regions wire](https://github.com/GustafMos/rsmps/wiki/Regions-wire): Areas found in the picture (such as faces or objects), each with a box.
- [Camera wire](https://github.com/GustafMos/rsmps/wiki/Camera-wire): A 3D camera: the point of view, field of view and what it carries with it.
- [Material wire](https://github.com/GustafMos/rsmps/wiki/Material-wire): What the surface of a 3D object looks like (color, shine, texture).
- [3D shape (SDF) wire](https://github.com/GustafMos/rsmps/wiki/3D-shape-SDF-wire): A solid 3D shape made from math (it can be combined and carved).
- [Water wire](https://github.com/GustafMos/rsmps/wiki/Water-wire): A water surface: its level, waves and tint.
- [Blast wire](https://github.com/GustafMos/rsmps/wiki/Blast-wire): An explosion: where and when it goes off, how big and how hard it pushes.
- [Surface mask wire](https://github.com/GustafMos/rsmps/wiki/Surface-mask-wire): Which places of a 3D model are worn, dirty or overgrown (edges, corners, tops), worked out from its shape on whatever model it reaches.
- [Web page wire](https://github.com/GustafMos/rsmps/wiki/Web-page-wire): A web page, from a Page node (wire it into another Page to make it a sub page).
- [Room wire](https://github.com/GustafMos/rsmps/wiki/Room-wire): One room as settings, from a Room Set (wire it into Nested Rooms).
- [Projects wire](https://github.com/GustafMos/rsmps/wiki/Projects-wire): The projects of a website (titles, words, tags, pictures), from a Project List, on one wire.
- [Part wire](https://github.com/GustafMos/rsmps/wiki/Part-wire): Some settings of one node type, from one of its part nodes, into that node's "parts" input.
- [Visitor wire](https://github.com/GustafMos/rsmps/wiki/Visitor-wire): Everything the visitor of a web page does, from Page Input (scroll, pointer, taps, open projects), on one wire.
- [Plane (tracked surface) wire](https://github.com/GustafMos/rsmps/wiki/Plane-tracked-surface-wire): Where a flat surface (a screen, a wall) is in a video frame, from Planar Track.
- [Sound wire](https://github.com/GustafMos/rsmps/wiki/Sound-wire): Sound.
- [Notes (MIDI) wire](https://github.com/GustafMos/rsmps/wiki/Notes-MIDI-wire): Musical notes (MIDI).
- [Body poses wire](https://github.com/GustafMos/rsmps/wiki/Body-poses-wire): Body poses found in the picture (where the head, arms and legs are).
- [Faces wire](https://github.com/GustafMos/rsmps/wiki/Faces-wire): Faces found in the picture, with their expressions.
- [3D model wire](https://github.com/GustafMos/rsmps/wiki/3D-model-wire): A real 3D model made of meshes.
- [Landscape wire](https://github.com/GustafMos/rsmps/wiki/Landscape-wire): A landscape height map.
- [Race road wire](https://github.com/GustafMos/rsmps/wiki/Race-road-wire): A closed race road (its center line and width).
- [Ragdoll wire](https://github.com/GustafMos/rsmps/wiki/Ragdoll-wire): When a 3D character goes limp and how hard it is knocked.
- [Path wire](https://github.com/GustafMos/rsmps/wiki/Path-wire): A curve or route through space (drawn on the picture or a 3D path) that things can follow.
- [Block world wire](https://github.com/GustafMos/rsmps/wiki/Block-world-wire): A 2D block world you can dig and build in.
- [Crowd wire](https://github.com/GustafMos/rsmps/wiki/Crowd-wire): A crowd of moving things, such as enemies (their places and health).
- [Sky wire](https://github.com/GustafMos/rsmps/wiki/Sky-wire): A sky and its light.
- [Animal poses wire](https://github.com/GustafMos/rsmps/wiki/Animal-poses-wire): Animal poses found in the picture (where the head, legs and tail are), for a 3D Animal to copy.
- [Curve wire](https://github.com/GustafMos/rsmps/wiki/Curve-wire): A curve (the shape a Curves setting uses); Curve Keyframes makes one that changes over the loop.
- [Letter effects wire](https://github.com/GustafMos/rsmps/wiki/Letter-effects-wire): Effects for the letters of a Text node (typing in, moving letters, letter colors), chained one after another.
- [Points wire](https://github.com/GustafMos/rsmps/wiki/Points-wire): A list of points in 3D, each carrying named values (color, size and any value you name); 3D models, paths, landscapes and pictures can all become points.
