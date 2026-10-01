<!-- breadcrumb -->
[Home](Home) > [Draw](menu-draw) > Line

< Previous: [Segment](draw-segment) | Next: [Ray](draw-ray) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-tool-lineThrough.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Line (tool)</h1>

*The infinite line through two points.*

<p align="center"><a href="images/diagrams/node-draw-line-effect.png"><img src="images/diagrams/node-draw-line-effect.png" width="480" alt="An infinite line through two clicked points, arrowheads at both ends."></a></p>

**Menu:** Draw > Line  |  **Node:** [Line](node-line)  |  **In depth:** [Lines, rays & segments](lines)

Click two points and the line runs through them, out to infinity both ways. Or select two points that already exist and pick the tool: it reads the selection and draws the line through them.

Both clicks work the way the [Point](draw-point) tool works, so a line can be pinned to the construction as it is drawn: click existing points and it takes them, click a crossing and it takes a real intersection point that keeps up when the crossing moves.

**Infinite is the whole reason to choose it.** A line registers crossings along its entire length, not just between the two points you clicked, so it reaches the geometry a [Segment](draw-segment) cannot. When a construction needs the far crossing, where two edges would meet if they carried on, this is the tool that gives it to you as a real point rather than something you approximate.

The two points stay the definition. Move either one and the line swings to follow; the line does not own them, it is described by them, which is what lets you build a whole figure and then adjust it from its two drivers.

## A line is not a guide

They look similar on screen and they behave nothing alike.

A **line** is a real object. Things are built on it, it can carry a style, and a point dropped where it crosses something else is a bound intersection point that tracks the crossing.

A **guide** is an annotation. Nothing is ever built on it, and a point dropped where a guide cuts an object comes out **free**, sitting at the right place but tied to nothing.

So the question to ask is whether you want the straight reference to be part of the construction or just help you aim. If anything downstream should follow it, draw a line. If it is scaffolding for your eye, use a guide and keep the construction clean. Lines you have finished with can be hidden and still snapped to: a retired construction host stays a live snap target even once it is out of sight. Guides have [Lock Guides](view-lock-guides) for the same sort of tidying.

Hold Shift on the second click to lock the angle. [Constraining with Shift](constrain) covers what the lock does and does not do.

< Previous: [Segment](draw-segment) | Next: [Ray](draw-ray) >

## Related

- **In the node graph:** [Line](node-line) - build the same line as a node.
- [Lines, rays & segments](lines): the three straight objects and when each is the right one.
- [Rulers & guides](view-show-guides): the annotation kind of straight reference.
