<!-- breadcrumb -->
[Home](Home) > [Primitives](nodes-primitives) > Circle: Center Point

< Previous: [Ray](node-ray) | Next: [Circle: Center Radius](node-circle-center-radius) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-circle-center-point.png" width="60" alt="Circle: Center Point node icon">&nbsp;&nbsp;&nbsp;Circle: Center Point (node)</h1>

*A circle at each center, through a second point on it - the radius is the distance between them.*

<p align="center"><a href="images/diagrams/node-circle-center-point-effect.png"><img src="images/diagrams/node-circle-center-point-effect.png" width="340" alt="A circle from two numbered points with a dashed radius spoke, filled in region orange, with a legend naming the sockets Center and On Circle."></a></p>

<p align="center"><a href="images/diagrams/node-circle-center-point.png"><img src="images/diagrams/node-circle-center-point.png" width="334" alt="Circle: Center Point node diagram"></a></p>

**Category:** [Primitives](nodes-primitives) | **Add menu:** Primitives > Circle: Center Point

Give it a center and a point that lies on the circle, and it draws the circle that passes through that point - so the radius follows the two points as they move, no number needed. Wire in lists of centers and on-circle points and it pairs them index-for-index, one circle per pair. For a radius set by a number, an arc, or a value field instead, use [Circle: Center Radius](node-circle-center-radius).

## Inputs

- **Center** (point): the center of the circle.
- **On Circle** (point): a point the circle passes through; its distance from the center is the radius.

## Outputs

- **Geometry** (region): a circle per center/point pair.

## What it is for

The circle to use when the size should come from the drawing rather than from a number you typed. Both the center and the size are decided by geometry, so the circle keeps up as that geometry changes.

Choose [Circle: Center Radius](node-circle-center-radius) instead when the size is the thing you want to control directly, or when you want several circles to share one radius.


< Previous: [Ray](node-ray) | Next: [Circle: Center Radius](node-circle-center-radius) >

## Related

- **In the modeling view:** [Circle: Center Point](draw-circle) - draw the same circle directly on the canvas.
