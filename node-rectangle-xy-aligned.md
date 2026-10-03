<!-- breadcrumb -->
[Home](Home) > [Primitives](nodes-primitives) > Rectangle: XY-Aligned

< Previous: [Elliptical Arc](node-elliptical-arc) | Next: [Rectangle: Directed](node-rectangle-directed) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-rectangle-xy-aligned.png" width="60" alt="Rectangle: XY-Aligned node icon">&nbsp;&nbsp;&nbsp;Rectangle: XY-Aligned (node)</h1>

*An axis-aligned rectangle from two opposite corners.*

<p align="center"><a href="images/diagrams/node-rectangle-xy-aligned-effect.png"><img src="images/diagrams/node-rectangle-xy-aligned-effect.png" width="400" alt="An axis-aligned rectangle from two numbered opposite corners, filled in region orange, with a legend naming the sockets Corner and Opposite."></a></p>

<p align="center"><a href="images/diagrams/node-rectangle-xy-aligned.png"><img src="images/diagrams/node-rectangle-xy-aligned.png" width="334" alt="Rectangle: XY-Aligned node diagram"></a></p>

**Category:** [Primitives](nodes-primitives) | **Add menu:** Primitives > Rectangle: XY-Aligned

Two diagonally opposite corners define an upright rectangle whose sides run along X and Y - the corners set its width and height, and it never tilts. It pairs the two corner lists index-for-index, one rectangle per pair. For a rectangle that can sit at any angle, use [Rectangle: Directed](node-rectangle-directed).

## Inputs

- **Corner** (point): one corner.
- **Opposite** (point): the diagonally opposite corner.

## Outputs

- **Region** (region): one rectangle per pair of corners.
- **Edges** (curve): its sides, as separate curves, grouped per shape.
- **Points** (point): its corners, grouped the same way.

The three are views of the same shape, so build on whichever suits. For what the shape was **built from**, rather than what it is, use [Explode](node-explode).

## What it is for

The everyday rectangle: two corners, sides square to the axes. Most useful as a frame or a boundary, something to trim a pattern against with [Intersect](node-intersect), or a tile to repeat.

Because the corners are point sockets, the rectangle can be driven by the drawing rather than typed. Wire two points measured off your construction and it resizes with them.


< Previous: [Elliptical Arc](node-elliptical-arc) | Next: [Rectangle: Directed](node-rectangle-directed) >

## Related

- **In the modeling view:** [Rectangle: XY-Aligned](draw-rect-xy) - draw the same rectangle directly on the canvas.
