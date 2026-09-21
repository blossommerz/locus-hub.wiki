<!-- breadcrumb -->
[Home](Home) > [Construct](nodes-construct) > Nearest Point

< Previous: [Point on Ellipse](node-point-on-ellipse) | Next: [Perpendicular Offset](node-perpendicular-offset) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-nearest-point.png" width="60" alt="Nearest Point node icon">&nbsp;&nbsp;&nbsp;Nearest Point (node)</h1>

*The one point, out of a set, that lies closest to a target location.*

<p align="center"><img src="images/diagrams/node-nearest-point.png" width="334" alt="Nearest Point node diagram"></p>

**Category:** [Construct](nodes-construct) | **Add menu:** Construct > Nearest Point

## Inputs

- **Points** (point): a set of points to choose from.
- **X** (number, editable) / **Y** (number, editable): the target location.

## Outputs

- **Point** (point): the single point in the set nearest (X, Y). Empty if the set is empty.

## What it's for

When several points come out of one node, Nearest Point picks the one you actually mean by pointing at *where* it should be. Its main use is disambiguating a crossing: [Intersection Points](node-intersection-points) returns **every** place two objects cross, and a target location singles out the one crossing you want - the same way the modeling view remembers which crossing an intersection picked.

< Previous: [Point on Ellipse](node-point-on-ellipse) | Next: [Perpendicular Offset](node-perpendicular-offset) >

## Related

- [Intersection Points](node-intersection-points): the usual source of the set.
- [Convert to Nodes](convert-to-nodes) uses it to reproduce a construction's chosen crossing: the target is the seed the original stored, so the rebuilt point lands on the same intersection.
