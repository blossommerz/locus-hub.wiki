<!-- breadcrumb -->
[Home](Home) > [Primitives](nodes-primitives) > Ray

< Previous: [Line](node-line) | Next: [Circle: Center Point](node-circle-center-point) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-ray.png" width="60" alt="Ray node icon">&nbsp;&nbsp;&nbsp;Ray (node)</h1>

*A half-line from each start point, through a second point, extended infinitely.*

<p align="center"><a href="images/diagrams/node-ray-effect.png"><img src="images/diagrams/node-ray-effect.png" width="480" alt="A ray from an Origin point through a Through point, in curve green, with an arrowhead at the far end."></a></p>

<p align="center"><a href="images/diagrams/node-ray.png"><img src="images/diagrams/node-ray.png" width="334" alt="Ray node diagram"></a></p>

**Category:** [Primitives](nodes-primitives) | **Add menu:** Primitives > Ray


## Inputs

- **Start** (point): the point the ray shoots out from.
- **Through** (point): the point the ray aims through before extending infinitely.

## Outputs

- **Ray** (curve): the half-line from the start through the second point.

## What it is for

A half-line: it starts at a point, passes through a second, and carries on forever that way. Mostly used as scaffolding, something for other geometry to meet or be measured against.

A ray is infinite, so it is not a shape you can fill or thicken. It will not bound a region, and nodes like [Fillet](node-fillet) and [Offset](node-offset) have nothing to bite on. Give one point and a list on the other socket and you get a fan of rays, one per point.


< Previous: [Line](node-line) | Next: [Circle: Center Point](node-circle-center-point) >

## Related

- **In the modeling view:** [Ray](draw-ray) - draw the same ray directly on the canvas.
