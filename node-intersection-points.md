<!-- breadcrumb -->
[Home](Home) > [Combine](nodes-combine) > Intersection Points

< Previous: [Split (Manual)](node-split-manual) | Next: [Data](nodes-data) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-intersection-points.png" width="60" alt="Intersection Points node icon">&nbsp;&nbsp;&nbsp;Intersection Points (node)</h1>

*A point wherever the boundaries of the two inputs cross (lines, circles, arcs, regions).*

<p align="center"><a href="images/diagrams/node-intersection-points-effect.png"><img src="images/diagrams/node-intersection-points-effect.png" width="440" alt="Two overlapping circles with accent dots at the two points where their boundaries cross, labeled intersection points - the node outputs the crossing points, not the shared area"></a></p>

<p align="center"><a href="images/diagrams/node-intersection-points.png"><img src="images/diagrams/node-intersection-points.png" width="334" alt="Intersection Points node diagram"></a></p>

Distinct from the boolean Intersect (which keeps the shared area).

**Category:** [Combine](nodes-combine) | **Add menu:** Combine > Intersection Points

## Inputs

- **A** (any): the first shape.
- **B** (any): the second shape.

## Outputs

- **Points** (point): the points where the two shapes cross.

## What it is for

Gives you a point wherever two shapes' boundaries cross. Not the shared area, which is what [Intersect](node-intersect) makes, but the crossings themselves, as points you can build on.

It reads boundaries, so it works on lines, circles, arcs and regions alike, and a region contributes its outline rather than its fill. The output is a list, since two shapes usually cross in more than one place.


< Previous: [Split (Manual)](node-split-manual) | Next: [Data](nodes-data) >

## Related

- **In the modeling view:** [Intersection Point](construct-intersection-point) - construct the same intersection points directly on the canvas.
