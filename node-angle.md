<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Angle

< Previous: [Length](node-length) | Next: [Radius](node-radius) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-angle.png" width="60" alt="Angle node icon">&nbsp;&nbsp;&nbsp;Angle (node)</h1>

*The interior angle at a vertex between two arms (Vertex->A, Vertex->B), in degrees 0-180; same units as Rotate's Angle.*

<p align="center"><a href="images/diagrams/node-angle-effect.png"><img src="images/diagrams/node-angle-effect.png" width="400" alt="A vertex with two arms A and B, the interior angle marked with an accent arc and read out as 58 degrees."></a></p>

<p align="center"><a href="images/diagrams/node-angle.png"><img src="images/diagrams/node-angle.png" width="334" alt="Angle node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Angle


## Inputs

- **Point A** (point): the end of the first arm.
- **Vertex** (point): the corner the angle is measured at.
- **Point B** (point): the end of the second arm.

## Outputs

- **Angle** (number): the interior angle in degrees (0-180).

## What it is for

Wire three points and read the corner between them. Useful when a later step needs a number rather than a shape: feed it into [Rotate](node-rotate), or into [Math](node-math) to work out a step angle from geometry you have already drawn.

It reads one point from each socket, the first, so a list of points gives you a single angle, not one per item. With any socket empty the output is 0.


< Previous: [Length](node-length) | Next: [Radius](node-radius) >
