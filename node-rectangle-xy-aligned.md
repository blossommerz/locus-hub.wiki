<!-- breadcrumb -->
[Home](Home) > [Primitives](nodes-primitives) > Rectangle: XY-Aligned

< Previous: [Elliptical Arc](node-elliptical-arc) | Next: [Rectangle: Directed](node-rectangle-directed) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-rectangle-xy-aligned.png" width="60" alt="Rectangle: XY-Aligned node icon">&nbsp;&nbsp;&nbsp;Rectangle: XY-Aligned (node)</h1>

*An axis-aligned rectangle from two opposite corners.*

<p align="center"><a href="images/diagrams/node-rectangle-xy-aligned-effect.png"><img src="images/diagrams/node-rectangle-xy-aligned-effect.png" width="400" alt="An axis-aligned rectangle from two opposite corner points, drawn in accent."></a></p>

<p align="center"><a href="images/diagrams/node-rectangle-xy-aligned.png"><img src="images/diagrams/node-rectangle-xy-aligned.png" width="334" alt="Rectangle: XY-Aligned node diagram"></a></p>

**Category:** [Primitives](nodes-primitives) | **Add menu:** Primitives > Rectangle: XY-Aligned

Two diagonally opposite corners define an upright rectangle whose sides run along X and Y - the corners set its width and height, and it never tilts. It pairs the two corner lists index-for-index, one rectangle per pair. For a rectangle that can sit at any angle, use [Rectangle: Directed](node-rectangle-directed).

## Inputs

- **Corner** (point): one corner.
- **Opposite** (point): the diagonally opposite corner.

## Outputs

- **Geometry** (region): one rectangle per pair of corners.

< Previous: [Elliptical Arc](node-elliptical-arc) | Next: [Rectangle: Directed](node-rectangle-directed) >

## Related

- **In the modeling view:** [Rectangle (XY-aligned)](draw-rect-xy) - draw the same rectangle directly on the canvas.
