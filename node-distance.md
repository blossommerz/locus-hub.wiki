<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Distance

< Previous: [Length](node-length) | Next: [Closest Points](node-closest-points) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-distance.png" width="60" alt="Distance node icon">&nbsp;&nbsp;&nbsp;Distance (node)</h1>

*The straight-line distance between two points, as a number; measure a span instead of deriving it (a hexagon's second-vertex-over, say).*

<p align="center"><a href="images/diagrams/node-distance-effect.png"><img src="images/diagrams/node-distance-effect.png" width="440" alt="Two points A and B with a dashed span between them and the distance read out as a number purple value, 24.0 mm."></a></p>

<p align="center"><a href="images/diagrams/node-distance.png"><img src="images/diagrams/node-distance.png" width="334" alt="Distance node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Distance


## Inputs

- **Point A** (point): the first point.
- **Point B** (point): the second point.

## Outputs

- **Distance** (number): the straight-line distance between them, in **mm**.

## What it is for

The span between two points as a number, for when a later step needs a measurement rather than a shape. Handy for deriving one dimension from another: the width of a tile from two corners you already built, fed into a Spacing input so the repeat always fits.

It reads one point from each socket, the first, so a list of points still gives a single number.


< Previous: [Length](node-length) | Next: [Closest Points](node-closest-points) >
