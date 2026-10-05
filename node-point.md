<!-- breadcrumb -->
[Home](Home) > [Primitives](nodes-primitives) > Point

< Previous: [Primitives](nodes-primitives) | Next: [Point: Polar](node-point-polar) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-point.png" width="60" alt="Point node icon">&nbsp;&nbsp;&nbsp;Point (node)</h1>

*A single point from an X and Y.*

<p align="center"><a href="images/diagrams/node-point-effect.png"><img src="images/diagrams/node-point-effect.png" width="300" alt="A single produced point, shown in point blue."></a></p>

<p align="center"><a href="images/diagrams/node-point.png"><img src="images/diagrams/node-point.png" width="334" alt="Point node diagram"></a></p>

**Category:** [Primitives](nodes-primitives) | **Add menu:** Primitives > Point


## Inputs

- **X** (number): the horizontal coordinate of the point, in **mm**.
- **Y** (number): the vertical coordinate of the point, in **mm**.

## Outputs

- **Point** (point): the point at those coordinates.

## What it is for

Makes a point from two numbers. The usual starting block when something in the graph needs a position that is not already on the canvas: a center to rotate about, an axis end, a corner to pin an image to.

Because X and Y are ordinary number sockets, they can be driven by anything: a slider, a [Math](node-math) result, a measurement taken off your drawing. That is the difference from placing a point by hand, which stays where you put it.


< Previous: [Primitives](nodes-primitives) | Next: [Point: Polar](node-point-polar) >

## Related

- **In the modeling view:** [Point](draw-point) - draw the same point directly on the canvas.
