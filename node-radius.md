<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Radius

< Previous: [Angle](node-angle) | Next: [Bounding Box](node-bounding-box) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-radius.png" width="60" alt="Radius node icon">&nbsp;&nbsp;&nbsp;Radius (node)</h1>

*The radius of a circle or arc (exact), or a segment's length, pulled out as a number.*

<p align="center"><a href="images/diagrams/node-radius-effect.png"><img src="images/diagrams/node-radius-effect.png" width="340" alt="A circle with a number purple radius spoke and its radius read out as 14.0 mm."></a></p>

<p align="center"><a href="images/diagrams/node-radius.png"><img src="images/diagrams/node-radius.png" width="334" alt="Radius node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Radius


## Inputs

- **Geometry** (any): the circle, arc, segment, or points to measure.

## Outputs

- **Radius** (number): the radius (or segment length) as a number, in **mm**.

## What Radius reads

**Radius** pulls a length out of whatever geometry you feed it, using the same rule as a Circle's Radius input:

- **A circle or arc**: its exact radius.
- **A segment, or two points**: the distance between the ends.
- **Three or more points**: their average distance from the centroid.

< Previous: [Angle](node-angle) | Next: [Bounding Box](node-bounding-box) >
